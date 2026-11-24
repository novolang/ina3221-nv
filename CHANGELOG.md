# Changelog

## 0.3.0 — 2026-11-24

The register reads and writes, and the bus set-up, are devices-nv's `RegPort` and `wiring_*` functions, and `Ina3221Port` is smaller by them.  The release depends on devices-nv 0.4.1.

### Breaking

- **`Ina3221Port` has the supertrait `RegPort` and no longer declares `read_regs` and `write_reg`.**  A type that implements `Ina3221Port` for a bus of its own moves those two methods, unchanged, into an `impl RegPort`.  *Migration:* with `use dev_bus.{ RegPort }`,

  ```novo
  impl RegPort for MyPort
      fn read_regs(self, reg: Int, n: Int, var dst: DevBytes) -> Bool [hw]
          ...
      fn write_reg(self, reg: Int, v: Int) -> Bool [hw]
          ...

  impl Ina3221Port for MyPort
      ...                      // the other methods stay where they are
  ```

  The package's own types are migrated.  A caller that holds one of them is unaffected.

### Deprecated

- `i2c_setup`, `alert_level_of`, `reg_read`, `reg_write`, `reg_set`: each is a one-line function over the method or the `wiring_*` function that replaces it, warns W1001 at a call with the replacement named, and is removed in the next release.  `Ina3221Port` itself is the driver's trait and stays.

### Changed

- The register helpers the module carried (`reg_read`, `reg_write`, `reg_set` over its port) are devices-nv's `RegPort` methods (`read_reg16_be`, `write_reg16_be`, `write_reg16_be_verified`); the module calls them as `p.read_reg16_be(reg)`.
- The bus set-up and the interrupt-level read are devices-nv's `wiring_i2c_setup`, `wiring_spi_setup` and `wiring_irq_level`, called with the part's rate and mode.
- `mon_flags_of` names its accumulator `flags`: the local `bits` shadowed the standard-library module and the build warned.
- Image size on nrf52840-dk, `.text` plus read-only data, before and after: 17,876 bytes before and 17,780 after on the read-out (nrf52-qemu: 9,052 and 9,020).

## 0.2.0 — 2026-11-12

Moves off its stand-ins onto devices-nv 0.4.0 and embedded-hal-nv 0.4.0. The release depends on both.

- `set_channel` on `Ina3221` is gone; `CurrentMonitor.mon_set_enabled`
  replaces it.
- `CurrentMonitor.mon_set_alert` sets the critical limit for
  `AlertCurrentOver`, taking microamps and converting them with the
  channel's shunt, and the power-valid upper limit for `AlertBusOver`,
  taking millivolts and refusing one below the lower limit.  Every other
  `MonAlert` value is refused.  The warning limit stays `set_warning`.
- `CurrentMonitor.mon_flags` answers `MON_FLAG_ALERT` for a critical, warning
  or sum flag, `MON_FLAG_READY` for Conversion Ready, and `MON_FLAG_OVERFLOW`
  when the shunt register of an enabled channel is at either end of its range.
  The read clears the flags in MASK/ENABLE, as `flags()` does.
- The three shunt resistances stay arguments of `attach`.

## 0.1.0

The first release: a driver for Texas Instruments' INA3221 three-channel
current and voltage monitor on an I2C bus.

- `Ina3221`, the type a board's device table builds with the shunt
  resistance of each of the three channels, implementing devices-nv's
  `CurrentMonitor` for three channels and `Identifiable`, with its own
  methods for the configuration, the flags, the alert limits and register
  access.
- The register access as functions over `Ina3221Port`, a trait that a type
  holding a bus implements, and the framing as functions over `I2cBus`.
  Each register is its own transaction.
- The manufacturer and die ID check: 0x5449 and 0x3220.  The bring-up resets
  the part and checks CONFIG.
- CONFIG as five fields (channel enables, averaging, bus and shunt
  conversion times, mode), each changed with the others kept, the time of a
  pass over the enabled channels, and a triggered conversion that answers
  its time and does nothing in a continuous mode.
- The shunt voltage (40 µV a step) and bus voltage (8 mV a step) of each
  channel, sign-extended from the upper 13 bits, and the current and power
  from the resistance given at `attach`; a saturated shunt register sets
  `overflow`.
- The critical and warning limits of each channel, the shunt-voltage sum and
  its limit, the summed channels and the latch bits, the alert flags with
  the channel numbering of the sheet's Table 8-33, and the power-valid
  limits.
- `ina3221_async.Ina3221Timed`, an implementation of `CurrentMonitorAsync`
  for a host scheduler.
- A device program, `examples/rail_monitor.nv`, and `tests/device_build.sh`,
  which builds it for the nRF52840 DK and the nRF54LM20 DK and runs the
  emulated board's image under QEMU.
- The suite runs over a double of the part and covers every line of `src/`;
  `tests/coverage.sh` measures it.

### Known

- Hardware verification: NOT VERIFIED.  No board carries an INA3221.
- The data sheet read is SBOS576C, May 2012, revised September 2026.  It
  gives one numeric example, a shunt voltage of -80 mV as 0xC180, which the
  suite uses, and none of the alerts.
- A reading is three transactions because the data sheet defines no read
  across registers.  A conversion can end between two of them in a
  continuous mode.
- `mon_set_shunt` accepts only the resistance the board was attached with,
  and writes nothing but the channel's enable bit: the part has no
  calibration.  `mon_read` answers `None` for a disabled channel.
- The SMBus alert response, the high-speed mode and the Power Valid and
  Timing Control pins as awaitable edges are not implemented.
- `Ina3221Timed` is a plain struct because an `async fn` cannot take a
  `@value` struct (E2015); an `async fn` is refused at the embedded tier, so
  it is for a host scheduler.
- The device program's images are 17,672 and 18,656 bytes of flash for the
  nRF52840 DK and the nRF54LM20 DK.  A reply from the part over either bus is
  NOT VERIFIED.
