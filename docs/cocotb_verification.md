# Verifying an OpenFrame design with cocotb

This guide covers how `cf verify` simulates an OpenFrame project, the Python API your tests can call, and how to write tests for your own design.

The published `caravel_cocotb` documentation and most examples online describe the **Caravel** environment (`Caravel_env`, firmware, `wait_mgmt_gpio`, `monitor_gpio(37, 0).binstr`). OpenFrame projects get a different, much smaller class, `OpenFrame_env`, and those examples do not run against it. Use this page instead. See [Differences from the Caravel API](#differences-from-the-caravel-api).

## Contents

- [How the simulation is put together](#how-the-simulation-is-put-together)
- [Running tests](#running-tests)
- [Anatomy of a test](#anatomy-of-a-test)
- [Adding a test](#adding-a-test)
- [API reference](#api-reference)
- [Behaviours to know before you write a test](#behaviours-to-know-before-you-write-a-test)
- [Pass, fail and timeouts](#pass-fail-and-timeouts)
- [Recipes](#recipes)
- [Telling the simulator about your RTL](#telling-the-simulator-about-your-rtl)
- [Gate-level simulation](#gate-level-simulation)
- [Results, logs and waveforms](#results-logs-and-waveforms)
- [Troubleshooting](#troubleshooting)
- [Differences from the Caravel API](#differences-from-the-caravel-api)
- [Where the source lives](#where-the-source-lives)

## How the simulation is put together

`cf verify` runs `venv-cocotb/bin/caravel_cocotb --openframe` from `verilog/dv/cocotb/`. That compiles and runs the design with Icarus Verilog inside the `chipfoundry/dv:cocotb` Docker image.

The simulated hierarchy is the whole chip, not just your macro:

| cocotb handle | Verilog module | What it is |
| :--- | :--- | :--- |
| `dut` | `caravel_top` | Testbench top, from `caravel/verilog/rtl/toplevel_cocotb.v` |
| `dut.uut` | `caravel_openframe` | The padframe, built from the real sky130 I/O cell models |
| `dut.uut.user_project` | `openframe_project_wrapper` | Your wrapper |
| `dut.uut.user_project.mprj` | `user_proj_timer` in the template | Whatever your wrapper instantiates |

Your test drives and reads the 44 **pads**. A signal only reaches your logic if your wrapper has configured that pad as an input, and a value only appears on a pad if your wrapper has configured it as an output. This is the same view a board has of the packaged chip, which is why the same test works for RTL and gate-level.

There is no management SoC, so there is no firmware. A test is a Python file only. The `.c` files and the `verilog/dv/firmware/` directory in the template are not used in OpenFrame mode.

The testbench declares three wires per pad `N` (0 to 43):

| Signal | Direction | Meaning |
| :--- | :--- | :--- |
| `dut.gpioN_en` | written by the test | 1: the testbench drives pad `N`. 0: the testbench leaves it floating. |
| `dut.gpioN` | written by the test | Value driven when `gpioN_en` is 1 |
| `dut.gpioN_monitor` | read by the test | Resolved value on pad `N`, whoever is driving it |

The `env` methods below are thin wrappers around these three signals.

## Running tests

Run `cf init` and `cf setup` once first, and install the IPs with `ipm install-dep --ip-root ip`.

```bash
cf verify --list
```

```bash
cf verify timer
```

```bash
cf verify timer --sim gl
```

```bash
cf verify --all
```

```bash
cf verify --all --sim gl
```

| Command | What runs |
| :--- | :--- |
| `cf verify <name>` | The one test called `<name>`, at RTL |
| `cf verify <name> --sim gl` | The same test against the netlists in `verilog/gl/` |
| `cf verify --all` | Every entry in `verilog/dv/cocotb/user_proj_tests/user_proj_tests.yaml` |
| `cf verify --all --sim gl` | Every entry in `user_proj_tests/user_proj_tests_gl.yaml` |
| `cf verify --tag <dir>` | The list `verilog/dv/cocotb/<dir>/<dir>.yaml` (`<dir>_gl.yaml` with `--sim gl`) |
| `cf verify --list` | Names of the available tests and test lists |

If `verilog/dv/cocotb/all_tests.yaml` (or `all_tests_gl.yaml`) exists, `--all` uses it in place of the `user_proj_tests/` lists.

`cf verify` exits non-zero when any test fails, so it can gate CI.

## Anatomy of a test

This is a complete test for the template's timer. It is the shape every OpenFrame test has.

```python
import cocotb
from cocotb.clock import Clock
from cocotb.triggers import ClockCycles, RisingEdge, Timer
from caravel_cocotb.caravel_interfaces import report_test, test_configure


@cocotb.test()          # 1. registers the coroutine with cocotb
@report_test            # 2. creates <test>.log and decides pass or fail
async def my_test(dut):                                    # 3. name = test name
    env = await test_configure(dut, timeout_cycles=20000)  # 4. power, reset, watchdog

    # The template wrapper takes its clock on pad 0 and its reset on pad 1.
    env.drive_gpio(1, 1)                                   # hold reset
    env.drive_gpio(0, 0)                                   # start driving pad 0
    cocotb.start_soon(Clock(dut.gpio0, 20, units="ns").start())
    await ClockCycles(dut.gpio0_monitor, 4)
    env.drive_gpio(1, 0)                                   # release reset

    await RisingEdge(dut.gpio0_monitor)
    await Timer(1, units="ns")                             # let outputs settle
    digit_en = env.monitor_gpio_range((5, 2))              # pads 5..2 as an int
    assert digit_en == 0b1110, f"digit_en was {digit_en:04b}"
```

1. `@cocotb.test()` must be the outer decorator and `@report_test` the inner one.
2. `@report_test` is required. Without it the run is reported as failed even if nothing went wrong.
3. The function name must be the test name you pass to `cf verify`. The runner looks for a log file named after the test, and `@report_test` names that file after the function.
4. `test_configure` returns an `OpenFrame_env`. Call it once, first.

## Adding a test

For a test called `uart_echo`:

1. Create `verilog/dv/cocotb/uart_echo/uart_echo.py` containing `async def uart_echo(dut)`, decorated as above.
2. Import it in `verilog/dv/cocotb/cocotb_tests.py`. This is the only place tests are discovered from:

   ```python
   from uart_echo.uart_echo import uart_echo
   ```

3. Create `verilog/dv/cocotb/uart_echo/uart_echo.yaml`. `cf verify --list` builds its list from these file names, so the file name must match the test name:

   ```yaml
   Tests:
       - {name: uart_echo, sim: RTL}
   ```

4. Add the test to both lists in `verilog/dv/cocotb/user_proj_tests/` so `--all` runs it:

   ```yaml
   # user_proj_tests.yaml
   Tests:
       - {name: uart_echo, sim: RTL}
   ```

   ```yaml
   # user_proj_tests_gl.yaml
   Tests:
       - {name: uart_echo, sim: GL}
   ```

5. Make sure every RTL file your wrapper needs is listed in `verilog/includes/` (see [Telling the simulator about your RTL](#telling-the-simulator-about-your-rtl)).

Steps 1 and 2 are enough for `cf verify uart_echo` to run.

A test-list entry accepts these keys:

| Key | Required | Meaning |
| :--- | :--- | :--- |
| `name` | yes | Test name |
| `sim` | no | `RTL` (default) or `GL` |
| `macros` | no | List of extra Verilog defines for this test only, for example `macros: [FAST_SIM]`. The design is recompiled for that test, and each define is also visible in Python as `"FAST_SIM" in cocotb.plusargs`. |

A list file can also pull in other lists with a top-level `includes: [other_list.yaml]`.

## API reference

Everything a test needs comes from one import:

```python
from caravel_cocotb.caravel_interfaces import report_test, test_configure
```

### `test_configure`

```python
env = await test_configure(dut, timeout_cycles=1000000, clk=<25>, timeout_precision=0.2,
                           num_error=<3>, start_up=True)
```

| Argument | Default | Meaning |
| :--- | :--- | :--- |
| `dut` | | The handle cocotb passes to your test |
| `timeout_cycles` | 1,000,000 | The test fails after this many cycles of the testbench clock |
| `clk` | `clk` in `design_info.yaml`, 25 | Testbench clock period in **ns**. 25 is 40 MHz. Pass 40 for 25 MHz. |
| `timeout_precision` | 0.2 | A warning is logged each time this fraction of `timeout_cycles` has elapsed |
| `num_error` | 3 | The test is aborted once more than this many errors have been logged |
| `start_up` | `True` | Run the power-up and reset sequence before returning |

With `start_up=True` it does the following, then returns the environment. At the default clock this takes 1275 ns (51 clock periods):

1. Starts the testbench clock (see [pad 38](#pad-38-carries-the-testbench-clock)).
2. Holds every supply at 0 for about 10 cycles, then raises them all.
3. Holds the `resetb` pad low for 20 cycles, then releases it. Your wrapper sees this on `resetb_l` and `resetb_h`.
4. Stops the testbench driving any pad.
5. Waits 10 more cycles.

`design_info.yaml` is generated by `cf setup` and is not tracked in git, so prefer passing `clk=` in the test if you need a different period.

### `report_test`

Decorator with no arguments. It opens `<function name>.log`, counts calls to `cocotb.log.error` and `cocotb.log.critical`, and writes the pass or fail line when your coroutine returns. See [Pass, fail and timeouts](#pass-fail-and-timeouts).

### `OpenFrame_env`

Pad numbers run from 0 to 43. Ranges are always written `(high, low)`, both inclusive, and the `low` pad is bit 0 of the integer.

**Driving pads.** These are plain calls, not awaitable. They take effect at the next simulator time step.

| Method | Effect |
| :--- | :--- |
| `env.drive_gpio(n, value)` | Start driving pad `n` with 0 or 1. The pad stays driven until you release it. |
| `env.drive_gpio_range((high, low), value)` | Drive pads `low`..`high` from the bits of `value` |
| `env.release_gpio(n)` | Stop driving pad `n`. It floats unless your design or a pull resistor drives it. |
| `env.release_gpio_range((high, low))` | Release pads `low`..`high` |

**Reading pads.** Also plain calls. They return a Python `int`.

| Method | Returns |
| :--- | :--- |
| `env.monitor_gpio(n)` | 0 or 1 for pad `n`. An `X` or `Z` pad returns **0**. |
| `env.monitor_gpio_range((high, low))` | Pads `low`..`high` packed into an int. `X` and `Z` bits read as 0. |

**Power and reset.** `test_configure` already calls these. Call them yourself only to exercise a reset or power cycle mid-test.

| Method | Effect |
| :--- | :--- |
| `await env.reset()` | `resetb` low for 20 testbench clock cycles, then high, then 1 more cycle |
| `await env.power_up()` | All supplies to 0 for 10 cycles, then to 1 for 10 cycles |
| `env.set_vdd(value)` | Set every supply to 0 or 1 immediately |
| `await env.disable_gpio_drivers()` | Release all 44 pads, then wait 1 cycle |
| `await env.start_up()` | `power_up`, `reset`, `disable_gpio_drivers` in that order |
| `env.setup_clock(period_ns)` | Starts the testbench clock. Already called by `test_configure`; do not call it again. |

**Attributes.**

| Attribute | Value |
| :--- | :--- |
| `env.dut` | `caravel_top`, the same handle your test received |
| `env.clk` | `dut.clock_tb`, the testbench clock. Use it with `ClockCycles(env.clk, n)`. |
| `env.user_hdl` | `dut.uut`, the `caravel_openframe` instance |
| `env.active_gpios_num` | 44 |
| `env.design_macros` | Named tuple of the Verilog defines the simulation was built with, for example `env.design_macros.OPENFRAME_IO_PADS` |

That is the whole class. There is nothing else on `env`.

### cocotb itself

`caravel_cocotb` is built on the cocotb 1.x API, so follow the [cocotb 1.9 documentation](https://docs.cocotb.org/en/v1.9.2/), not the 2.x one. In particular triggers take `units="ns"`. The pieces you will use most are `Timer`, `RisingEdge`, `FallingEdge`, `ClockCycles`, `First`, `with_timeout` from `cocotb.triggers`, `Clock` from `cocotb.clock`, `cocotb.start_soon` and `cocotb.log`.

## Behaviours to know before you write a test

Each of these was confirmed by running it against the template.

### Pad 38 carries the testbench clock

The testbench wires its clock directly onto pad 38, permanently. The period is the `clk` value above.

- If your wrapper configures pad 38 as an input, your design has a free-running clock with no code in the test.
- If your clock is on another pad, drive it yourself. See [A clock on any pad](#a-clock-on-any-pad).
- Never call `env.drive_gpio(38, ...)`. Two drivers then fight and the pad goes to `X`.
- Do not use pad 38 as an output in a design you intend to simulate this way.

The timeout watchdog and `ClockCycles(env.clk, n)` count this clock, not your design's clock.

### `X` and `Z` read as 0

`monitor_gpio` cannot tell "driven low" from "not driven" or "contention". A pad left in analog mode reads 0. An output pad that the testbench is also driving reads 0. To see the real state, read the wire directly:

```python
raw = env.dut.gpio7_monitor.value.binstr    # '0', '1', 'x' or 'z'
```

When a check fails on an unexpected 0, look at this first.

### A drive is not visible until time advances

`drive_gpio` followed immediately by `monitor_gpio` returns the old value. Await something in between, even `Timer(1, units="ns")`. In the same way, after a clock edge wait a nanosecond before sampling outputs so you read the new value rather than racing it.

### Range arguments are `(high, low)`

`env.monitor_gpio_range((12, 6))` reads pads 6 to 12 with pad 6 as bit 0. Written the other way round, `(6, 12)`, it reads nothing and returns 0 without any error. The same applies to `drive_gpio_range` and `release_gpio_range`.

### Out-of-range pads fail the test quietly

`drive_gpio(44, 1)` does nothing and `monitor_gpio(44)` returns 0. Each logs an error, so the test is reported as failed when it ends, but execution carries on until then.

### The pad configuration is part of what you are testing

The pad cells are the real sky130 models. If a pad is not configured as an input, your logic sees a constant on `gpio_in`, whatever the test drives. Pull-ups and pull-downs work: an undriven pad in `CF_gpio_config` mode 3 reads 1.

### Registers start as `X`

Icarus is a 4-state simulator. A register holds `X` until something assigns it, and an `X` in a condition or a counter usually stays `X`. Verilator and an FPGA start every register at a definite value, so a design can pass there and produce only `X` here.

- Hold reset for as long as the design really needs. If the reset pad goes through a synchronizer or a debouncer, a pulse of a few clocks never reaches the logic.
- Logic with no reset at all, such as a debounce counter, only becomes defined once its inputs force it to. Drive its input low, then high, so it sees a transition.
- Check that reset arrived before testing anything else: `dut.uut.user_project.<path>.rst.value.binstr`.

Gate-level simulation behaves the same way, so this also matters for the hardened design.

### A coroutine that is not awaited does nothing

Calling an `async def` helper without `await` (or `cocotb.start_soon`) creates the coroutine and discards it. Nothing is driven and no error is raised. The only trace is a line in `test.log`: `RuntimeWarning: coroutine 'send_bits' was never awaited`.

### `UART` and `SPI` from `caravel_cocotb` do not work here

Both helper classes are importable but need methods that only `Caravel_env` has. Constructing either with an `OpenFrame_env` raises `AttributeError: 'OpenFrame_env' object has no attribute 'get_clock_obj'`. Use the [UART recipe](#uart) below.

## Pass, fail and timeouts

A test **passes** only if its coroutine returns normally and no error was logged. The runner decides by looking for the line `Test passed with (0)criticals (0)errors` in `<test>.log`.

A test **fails** when any of these happens:

| Cause | What you see |
| :--- | :--- |
| An `assert` fails or any exception is raised | The traceback in the log |
| `cocotb.log.error(...)` or `cocotb.log.critical(...)` was called at least once | `Test failed with (0)criticals (1)errors` when the test ends. The test keeps running after the call. |
| More than `num_error` errors were logged | Aborted on the spot with `Test failed with max number of errors 3` |
| `timeout_cycles` testbench clock cycles elapsed | `SimTimeoutError: simulation exceeds the max number of cycles` |

`cocotb.log.warning` never fails a test. The `simulation are only N cycles away from TIMEOUT` messages are warnings of this kind, logged at every 20% of the budget.

Use `assert` for checks that make the rest of the test pointless, and `cocotb.log.error` when you want the test to carry on and report several mismatches.

**Choosing `timeout_cycles`.** A passing test ends by logging what it used:

```
Cycles consumed = 2054 recommened timeout = 2260 cycles
```

Run once with a generous budget, then set `timeout_cycles` a little above the recommended figure. The count is in testbench clock periods (25 ns by default), so 1 ms of simulated time is 40,000 cycles.

## Recipes

The helper functions in this section were run through the real padframe, using a wrapper that loops an input pad back to an output pad.

### A handle for a pad

Triggers such as `RisingEdge` need a simulator handle, not a pad number:

```python
def pad(env, n):
    """Handle for the value on pad n, for use with RisingEdge / FallingEdge."""
    return env.dut._id(f"gpio{n}_monitor", False)
```

For a fixed pad number `dut.gpio15_monitor` is the same thing.

### A clock on any pad

`Clock` drives the `gpioN` wire, and one `drive_gpio` call beforehand switches the pad driver on:

```python
env.drive_gpio(0, 0)
cocotb.start_soon(Clock(dut.gpio0, 20, units="ns").start())     # 50 MHz on pad 0
await ClockCycles(dut.gpio0_monitor, 4)                          # wait 4 of *its* cycles
```

### Waiting for the design

```python
await RisingEdge(pad(env, 15))                                   # until pad 15 rises
await with_timeout(FallingEdge(pad(env, 15)), 2000, "ns")        # or fail after 2 us
hit = await First(RisingEdge(pad(env, 15)), Timer(10_000, units="ns"))   # whichever is first
```

`with_timeout` raises `SimTimeoutError` if the edge never comes, which fails the test with a clear traceback long before the global watchdog would.

### Counting edges in the background

Useful for skipping video lines or frames without computing exact cycle counts:

```python
async def count_edges(env, n, counter):
    while True:
        await RisingEdge(pad(env, n))
        counter[0] += 1

hsyncs = [0]
task = cocotb.start_soon(count_edges(env, 20, hsyncs))
...
task.kill()
```

To wait for the Nth edge directly, `await ClockCycles(pad(env, 20), N)` counts rising edges of any signal.

### UART

8 data bits, no parity, 1 stop bit, LSB first. `bit_ns` is the bit period in nanoseconds, for example 8680 for 115200 baud.

```python
async def uart_send(env, pin, byte, bit_ns):
    """Drive one 8N1 frame into the chip on pad `pin`."""
    env.drive_gpio(pin, 0)                              # start bit
    await Timer(bit_ns, units="ns")
    for i in range(8):
        env.drive_gpio(pin, (byte >> i) & 1)
        await Timer(bit_ns, units="ns")
    env.drive_gpio(pin, 1)                              # stop bit; line idles high
    await Timer(bit_ns, units="ns")


async def uart_recv(env, pin, bit_ns):
    """Wait for one 8N1 frame from the chip on pad `pin` and return the byte."""
    await FallingEdge(pad(env, pin))                    # start bit
    await Timer(bit_ns + bit_ns // 2, units="ns")       # middle of data bit 0
    byte = 0
    for i in range(8):
        byte |= env.monitor_gpio(pin) << i
        await Timer(bit_ns, units="ns")
    assert env.monitor_gpio(pin) == 1, "UART framing error: stop bit is not 1"
    return byte
```

Drive the receive line to its idle level (`env.drive_gpio(rx_pin, 1)`) before the design comes out of reset, otherwise it sees a floating input.

To send a stimulus and wait for a reply that may start before the stimulus has finished, start the receiver first:

```python
rx = cocotb.start_soon(uart_recv(env, TX_PAD, BIT))
await uart_send(env, RX_PAD, 0x41, BIT)
reply = await with_timeout(rx, 20 * BIT, "ns")
assert reply == 0x41, f"got {reply:#04x}"
```

### PS/2 keyboard

One device-to-host frame: start bit, 8 data bits LSB first, odd parity, stop bit. Data changes while the clock is high and the host samples on the falling edge. The default half period of 40 us gives a 12.5 kHz clock; one frame takes about 0.9 ms.

```python
async def ps2_send(env, clk_pin, data_pin, scancode, half_ns=40_000):
    bits = [0] + [(scancode >> i) & 1 for i in range(8)]
    bits.append(1 - (bin(scancode).count("1") & 1))     # odd parity
    bits.append(1)                                      # stop
    for b in bits:
        env.drive_gpio(data_pin, b)
        await Timer(half_ns, units="ns")
        env.drive_gpio(clk_pin, 0)
        await Timer(half_ns, units="ns")
        env.drive_gpio(clk_pin, 1)
    env.drive_gpio(data_pin, 1)                         # idle
    await Timer(half_ns, units="ns")
```

Drive both lines high before the first frame. A key press and release is the make code followed by `0xF0` and the code again:

```python
env.drive_gpio(PS2_CLK, 1)
env.drive_gpio(PS2_DATA, 1)
for code in (0x1C, 0xF0, 0x1C):                         # 'A' down, then up
    await ps2_send(env, PS2_CLK, PS2_DATA, code)
```

### Looking inside the design

At RTL you can read any internal signal by hierarchy, which helps when a pad-level check fails:

```python
state = dut.uut.user_project.mprj.timer.dig_cnt.value
```

Keep these out of pass/fail checks. Synthesis renames and removes internal signals, so a test that depends on them cannot run at gate level.

### One test file for RTL and gate-level

The simulation type is available if a test needs to differ, for example to run fewer iterations at gate level:

```python
is_gl = "GL" in cocotb.plusargs
```

## Telling the simulator about your RTL

The simulator does not read your OpenLane configs. It compiles the files listed in `verilog/includes/`:

| File | Used for |
| :--- | :--- |
| `includes.rtl.caravel_user_project` | RTL simulation |
| `includes.gl.caravel_user_project` | Gate-level simulation |

If files named `includes.rtl.openframe_user_project` and `includes.gl.openframe_user_project` exist, they are used instead. The template ships only the `caravel_user_project` names.

One file per line:

```
# comment
-v $(USER_PROJECT_VERILOG)/rtl/my_block.v
-v $(USER_PROJECT_VERILOG)/rtl/terminal/*.sv
-v $(USER_PROJECT_VERILOG)/../ip/CF_gpio_config/rtl/CF_gpio_config.v
```

Rules:

- A line must start with `-v` or `-sv`. Both behave the same. **Any other line is ignored without a message.**
- `$(USER_PROJECT_VERILOG)` is your `verilog/` directory. `$(PDK_ROOT)`, `$(PDK)` and `$(CARAVEL_VERILOG_PATH)` are also substituted.
- `*` wildcards are expanded.
- `verilog/rtl` is always on the include search path. To add another directory, put `-I <dir>` between the `-v` and the file name on any one line. It applies to the whole compile:

  ```
  -v -I $(USER_PROJECT_VERILOG)/rtl/terminal $(USER_PROJECT_VERILOG)/rtl/terminal/palette.sv
  ```

  A `-I` or `-i` on a line of its own is ignored, like any other line that does not start with `-v` or `-sv`.
- The listed files are turned into one file of `` `include `` statements, in the order listed, and compiled as a single unit by `iverilog -g2012`. Order therefore matters: list packages and definitions before the files that use them. A `` `default_nettype none`` or a `` `define`` in one file carries into the files after it, so end each file with `` `default_nettype wire``.
- A file whose name ends in `defines.v` is moved to the front.
- Your SystemVerilog has to be accepted by Icarus Verilog 12 as well as by the synthesis flow. See [SystemVerilog that Icarus rejects](#systemverilog-that-icarus-rejects).

You do not list the padframe, the I/O cells or the `sky130_fd_sc_hd` and `sky130_fd_sc_hvl` standard cells. The harness adds those. List everything else your wrapper instantiates, including simulation models for IP macros such as ROMs and SRAMs.

These defines are set for every simulation: `OPENFRAME`, `COCOTB_SIM`, `FUNCTIONAL`, `USE_POWER_PINS`, `UNIT_DELAY=#1`, `IVERILOG`, `sky130`, and `SIM` (set to `"RTL"` or `"GL"`). Gate-level adds `GL`. Because `USE_POWER_PINS` is defined, every module with power ports must have them connected, in RTL simulation too.

### SystemVerilog that Icarus rejects

Icarus Verilog 12 supports less SystemVerilog than Verilator or Quartus. Two constructs are known to stop a design that those tools accept:

| Construct | What Icarus does | Portable form |
| :--- | :--- | :--- |
| `$bits(<signal>)` in a parameter override, as in `foo #(.W($bits(data))) u (...)` | Crashes. `compilation.log` ends with `Segmentation fault` and no other message. | `$bits(<type>)`, or the constant that sizes the signal |
| An enum assigned from a conditional, as in `state = c ? A : B;` | `error: This assignment requires an explicit cast.` | `if (c) state = A; else state = B;` |

When `compilation.log` ends in `Segmentation fault`, search it for `error:` first. Icarus often crashes after reporting a real error further up, and the lines starting `sorry:` are only notes.

### Data files and the working directory

The simulator's working directory is the test's own results directory, `verilog/dv/cocotb/sim/<run>/<SIM>-<test>/`. It is created empty for every run, so a relative path in `$readmemh` or `$fopen` never finds a file, and you cannot put files there beforehand.

Use an absolute path built from `USER_PROJECT_ROOT`, a string define the flow sets to the project root for every simulation:

```verilog
`ifdef USER_PROJECT_ROOT
    $readmemh({`USER_PROJECT_ROOT, "/verilog/rtl/font.hex"}, mem);
`else
    $readmemh("font.hex", mem);
`endif
```

The project root is mounted in the container at the same path, so this works under Docker. A missing file is not fatal: Icarus prints `$readmemh: Unable to open ... for reading` in `test.log` and carries on with the memory full of `X`.

## Gate-level simulation

`--sim gl` runs the same Python test against `verilog/gl/*.v`, the netlists that `cf harden` writes. Before running it:

1. Harden every macro and then the wrapper, so the netlists match your RTL.
2. List each netlist in `includes.gl.caravel_user_project`, macros before the wrapper.
3. Add the simulation models of any hard IP (ROM, SRAM) to the same file. A netlist only instantiates them.

Some IPs ship an empty or all-zero model and need a step of their own before they simulate with real contents. `CF_ROM_SYNC` is one: its shipped model reads as zeros, and `hdl/gl/CF_ROM_SYNC.v` is an empty blackbox. Generate a programmed model from your image with the script in the IP, then list `build/CF_ROM_SYNC_sim.v` in both include files in place of the shipped model:

```bash
cd ip/CF_ROM_SYNC && python3 scripts/program_cf_rom_sync.py image.hex --sim build/CF_ROM_SYNC_sim.v --lvs build/CF_ROM_SYNC_lvs.v --image-out build/CF_ROM_SYNC.rom
```

The generated model holds one image for the module, so every `CF_ROM_SYNC` instance reads the same bytes. A design whose ROM instances differ needs a model that loads a file per instance; see [Data files and the working directory](#data-files-and-the-working-directory). The IP's `doc/PROGRAMMING.md` has the details.

### `CF_SRAM` macros at gate level

A netlist that contains a `CF_SRAM` macro needs one extra step, or every pad reads `X`.

The SRAM has two supply-switch control pins, `vpwrac` and `vpwrpc`, which the RTL ties to `1'b1`. Hardening turns that constant into a tie cell powered from `vccd1`. The SRAM's simulation model drives its supply pins while those controls are not 1, and at time 0 the tie cell's output is `X`. The model therefore drives `X` onto `vccd1`, which keeps the tie cell at `X`, and the supply never recovers. RTL simulation is not affected because the constant is a real 1.

[`add_ram_workaround.py`](https://github.com/chipfoundry/caravel_user_sram/blob/main/verilog/dv/add_ram_workaround.py) from the `caravel_user_sram` example fixes this. It rewrites those two connections in the netlist to `1'b1` when `COCOTB_SIM` is defined, which the flow defines for every simulation, and leaves them unchanged for every other tool. Copy it to `verilog/dv/` and run it on each netlist that instantiates the SRAM:

```bash
venv-cocotb/bin/python verilog/dv/add_ram_workaround.py --gl verilog/gl/openframe_project_wrapper.v
```

- It edits the file in place. Hardening writes a new netlist, so run it again after every `cf harden`.
- It only matches a connection followed by a comma. If `vpwrac` or `vpwrpc` is the last connection of an instance it is left alone, so check with `grep -c COCOTB_SIM` that you get two matches per SRAM instance.

Gate-level is much slower. For the template's timer, RTL took 3 s and gate-level 44 s on the same machine, most of it compiling the cell library. Run RTL on every change and gate-level before submission.

## Results, logs and waveforms

Each run writes to a new directory, `verilog/dv/cocotb/sim/cf_verify_<timestamp>/`:

| Path | Contents |
| :--- | :--- |
| `runs.log` | One line per test: status, duration, seed |
| `RTL-<test>/<test>.log` | Your `cocotb.log` messages and the pass or fail line. Start here. |
| `RTL-<test>/test.log` | Full simulator output, including the exact command that was run |
| `RTL-<test>/passed` or `failed` | Empty marker file |
| `RTL-<test>/waves.vcd` | Waveform of the whole chip |
| `RTL-compilation/compilation.log` | Icarus Verilog errors |
| `RTL-compilation/includes.v` | The generated list of `` `include `` lines, in compile order |

Gate-level directories are named `GL-<test>` and `GL-compilation`.

Waveforms are written when a run contains fewer than 10 tests. Open them with GTKWave or Surfer. The signals of interest are `caravel_top.gpioN_monitor` and everything under `caravel_top.uut.user_project`.

The dump covers the full hierarchy and grows quickly: 1.3 ms of RTL simulation of the template produced a 45 MB file. For a long test, run the same tool without waveforms:

```bash
cd verilog/dv/cocotb && ../../../venv-cocotb/bin/caravel_cocotb -t <test> --openframe -no_wave
```

Add `-sim GL` for gate-level. `-clk <ns>` changes the default clock period for that run.

As a rough guide to run time, the same 1.3 ms (51,000 testbench cycles) of the template took 18 s at RTL. A larger design is slower.

## Troubleshooting

| Symptom | Cause |
| :--- | :--- |
| `Include file .../ip/CF_gpio_config/rtl/CF_gpio_config.v not found` followed by `Unable to find the root module "caravel_top"` | IPs are not installed. Run `ipm install-dep --ip-root ip`. The second message is a consequence of the first; any missing file in `verilog/includes/` produces the same pair. |
| `Compilation failed. See: .../compilation.log` but `compilation.log` shows no error and the simulation clearly ran | No `<test>.log` was produced. The test function's name differs from the test name, or `@report_test` is missing. |
| `AttributeError: 'function' object has no attribute 'counter'` at 0 ns | `@report_test` is missing |
| `Test(s) ['x'] doesn't exist in ['module_trail']` | The test is not imported in `cocotb_tests.py`, or the name is misspelled |
| `FileNotFoundError: ... user_proj_tests/user_proj_tests.yaml` | `--all` needs that list file. See [Adding a test](#adding-a-test). |
| A pad always reads 0 | It is `X` or `Z`. Read `dut.gpioN_monitor.value.binstr`. `z`: nothing drives it, so check the pad's output configuration. `x`: contention, or an uninitialised register behind it. |
| Your design never sees an input you drive | The pad is not configured as an input, or the test drove it but never awaited anything |
| Outputs stay `X` at RTL | Reset never reached the logic, or the clock pad is not being driven. See [Registers start as `X`](#registers-start-as-x). |
| The design ignores a stimulus the test "sent" | The helper was called without `await`. Look for `was never awaited` in `test.log`. |
| `Include file x.svh not found` | The directory is not on the include path. Add `-I <dir>` to a `-v` line; see [Telling the simulator about your RTL](#telling-the-simulator-about-your-rtl). |
| `Segmentation fault` at the end of `compilation.log` | Icarus crashed on a construct it does not support. See [SystemVerilog that Icarus rejects](#systemverilog-that-icarus-rejects). |
| `$readmemh: Unable to open ... for reading` | Relative path. See [Data files and the working directory](#data-files-and-the-working-directory). |
| Every pad is `X` at gate level, including the ones the test drives | A supply inside the wrapper is `X`, so every cell output is `X`. Read `dut.uut.user_project.vccd1.value.binstr`. If it is `x` while `dut.vccd1_tb` is `1` and the design contains a `CF_SRAM` macro, the netlist needs the [SRAM workaround](#cf_sram-macros-at-gate-level). |
| `AttributeError: 'OpenFrame_env' object has no attribute ...` | The code was written for `Caravel_env`. See the table below. |
| `cf verify` stops with `caravel_cocotb not found` | Run `cf setup --only-cocotb` |
| `cf verify --list` ends in a `FileNotFoundError` for `.cf/project.json` | Run `cf init` first |
| Passes at RTL, fails at GL | Netlists in `verilog/gl/` are older than the RTL, a macro model is missing from the GL include list, or the test depends on internal signals |

## Differences from the Caravel API

If you are adapting a Caravel test or reading the upstream documentation:

| Caravel (`Caravel_env`) | OpenFrame (`OpenFrame_env`) |
| :--- | :--- |
| `monitor_gpio(h, l)` or `monitor_gpio((h, l))`, returns a `BinaryValue` (`.integer`, `.binstr`) | `monitor_gpio(n)` for one pad, `monitor_gpio_range((h, l))` for several. Both return a plain `int`. |
| `drive_gpio_in(bits, data)` | `drive_gpio(n, value)` or `drive_gpio_range((h, l), value)` |
| `release_gpio(bits)` | `release_gpio(n)` or `release_gpio_range((h, l))` |
| `wait_mgmt_gpio`, `drive_mgmt_gpio`, `monitor_mgmt_gpio` | None. There is no management SoC. |
| `release_csb`, `enable_csb`, `disable_csb`, `hk_write_backdoor`, `hk_read_backdoor` | None. There is no housekeeping SPI. |
| `configure_gpio_defaults`, `GPIO_MODE` | None. Pads are configured by your wrapper. |
| `get_clock_obj`, `get_clock_period` | None. Use the `clk` you passed to `test_configure`. |
| `UART(env)`, `SPI(env)` | Not usable. See [Recipes](#recipes). |
| A `<test>.c` firmware file per test | Not used |
| 38 GPIOs, 0 to 37 | 44 GPIOs, 0 to 43, with the testbench clock on 38 |

`test_configure` and `report_test` are the same functions in both.

## Where the source lives

The API is small enough to read. After `cf setup` the exact code your tests run is on disk:

| What | Local path | Upstream |
| :--- | :--- | :--- |
| `OpenFrame_env` | `venv-cocotb/lib/python3.*/site-packages/caravel_cocotb/interfaces/openframe.py` | [caravel-sim-infrastructure](https://github.com/chipfoundry/caravel-sim-infrastructure/blob/main/cocotb/caravel_cocotb/interfaces/openframe.py) |
| `test_configure`, `report_test` | `.../caravel_cocotb/interfaces/common_functions/test_functions.py` | [same repository](https://github.com/chipfoundry/caravel-sim-infrastructure/blob/main/cocotb/caravel_cocotb/interfaces/common_functions/test_functions.py) |
| Testbench top (`caravel_top`, `gpioN` wires, clock on pad 38) | `caravel/verilog/rtl/toplevel_cocotb.v` | [caravel-lite](https://github.com/chipfoundry/caravel-lite/blob/main/verilog/rtl/toplevel_cocotb.v) |
| Padframe | `caravel/verilog/rtl/caravel_openframe.v` | same |
| Example test | `verilog/dv/cocotb/timer/timer.py` | this repository |

The copy under `venv-cocotb/` is mounted into the Docker container, so it is the code that executes.

This page was checked against `caravel_cocotb` 2.1.0, cocotb 1.9.2, `chipfoundry-cli` 2.7.4 and harness tag `2026.2.9`.
