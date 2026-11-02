# RH850 MCU CAN device

Read this README and the paired App README before changing the image contract.
Keep the Classical and FD projects independent;preserve existing RL78 golden
samples and MCU host firmware. Current user scope is offline only.

- Handwritten embedded C90,block-start declarations,English comments.
- common/can_v4 mirrors standalone v4 service/driver,not its board/startup/demo.
  ISP config/board/wrapper retain EVM684/16MHz/CAN1+CAN4 and exact filters.
  CanPorts_Read services TX/status but never polls IRQ-owned RX hardware.
  Reply success requires matching DONE;unconfirmed TX faults only that bus.
  No automatic restart/replay/error-flag clear or new control wire commands.
  Preserve protocol owner across any explicit service-level channel control.
- EVM R7F701684/100pins/1MiB/X1=16MHz,CPU120/CAN40. Boot64KiB,
  App capacity960KiB;Flash geometry38blocks. ECC startsFEDE0000.
- can_port_config.h numericENABLE_PORT_CAN0..5 defaultsCAN1/CAN4.
  Per-port FIFO[channel]/RAM queue/TX0,counters and source-bus replies.
  Shared RX IRQ23,bounded round-robin;no main-loop RX polling fallback.
  Keep the port core/config identical to both Boot projects and standalone
  Classical Transfer. Use unique filters/FIFOs and the checked RAM budget.
- RESET0A claims one staging bus;other buses have discovery/INFO only.
  Release on ownerABORT/reset or pre-START30s idle;preserve ever_started.
- Keep image_metadata_config.h / can_boot_config.h / boot_app_handoff.h separate.
  image_metadata.c/.h and tools/app_config.ps1 mirror the Tool golden helpers.
- Users edit App app_image_config.h and app_irq_handlers.h. No JSON/Python
  firmware inputs. CS+ prebuild generates identity/full512-entry tables and
  no-channel SC timer projection;postbuild checks actual MOT/map before BIN.
- Boot64KiB/App10000/metadata10100/256B/EBASE10200/INTBP10400/code11000.
  Preserve512-byte Boot spare,AA/55 owner,EIRET,App-local mappings and CRC gates.
- FCL App erase32KiB,write256B. Erase on first64B block in region;merge four
  blocks in RAM. Last-block replay never erases/writes. ACK is session
  acceptance,not per64B power-loss durability. Full CRC/vector checks gate END.
- Guard ordinary RAM/stack,debugger,call-free RAM reader,FCL copy ordering and
  extent,cookie/ECC initialization. Do not read unknown Code Flash directly.
- Valid installed App supplies version floor;force0E skips ordering only for
  its transaction. No persistent floor/unlock/automatic erase or RUN retries.
- App-only builds never change Boot images. Test independent IRQ additions
  against actual linked table,not only generated text.
- Sync RH850_CAN_DEVICE_GUIDE,MD/Web/PDF and engineering verification after
  functional changes. Native models are not physical CAN/Flash/ECC acceptance.

## User code entry

Use project-local custom_func.c hardware_init()/loop() callbacks. Preserve the
selected main/startup adapter and role-specific initialization/handoff ordering.
Keep generated main sources from becoming a second active entry. Preparation
templates and SC checks must preserve these bindings. Expand handwritten control
flow with braces and one statement per line; do not introduce transfer_main.c
or transfer_fd_main.c.

## Local source ownership

Each Boot/App/Transfer owns all sources, headers and build tools needed to compile.
No sibling checkout, absolute source path or parent-directory include is permitted.
Use hal/can, hal/device, hal/image, hal/flash and hal/isp by function; do not add
common or version-number directories. Root headers remain local editable contracts.
Project orchestration belongs in custom_func.c hardware_init()/loop(), not a
separate runtime entry source. Preserve role-specific ordering and SC bindings.
Keep local Boot/App contracts compatible; App-only builds cannot modify Boot.

## Diagnostic console

Use the existing project-local retarget.c/.h tiny_printf directly for foreground
text and full original format support. retarget.c retains C99/long long and
float support; other handwritten modules retain C90 style. Do not strip formats.
SendChar is its sole bounded UART0 output hook.
Keep protocol data separate; no printf/formatting in ISR or Flash P/E paths.
Do not reintroduce Device_Log/Device_LogHex/UartChar or manual numeric printers.
