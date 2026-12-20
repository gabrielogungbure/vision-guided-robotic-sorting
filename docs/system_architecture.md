# System architecture

## Functional blocks

1. **Product presentation:** presents the product within the inspection workspace.
2. **Image acquisition:** OnRobot Eyes captures the product image.
3. **Vision processing:** OpenCV-based processing evaluates the documented product attributes.
4. **Control coordination:** Siemens S7-1200 coordinates the automation sequence using the signals and interfaces implemented in the original system.
5. **Robot manipulation:** UR5e performs the programmed handling/sorting operation using the installed gripper.
6. **Operator interface:** WinCC provides the documented operator-facing status and controls.

## Conceptual flow

```text
Product presentation
        |
        v
OnRobot Eyes image acquisition
        |
        v
OpenCV image processing / inspection
        |
        v
Inspection result and process coordination
        |
        +----------------------+
        |                      |
        v                      v
Siemens S7-1200 PLC       WinCC HMI
        |
        v
UR5e + soft gripper
        |
        v
Sorting / handling action
```

This is a functional overview, not a verified wiring or network diagram. Add actual signal names, protocol, handshakes, timing and safety architecture only from the original design records.
