.. currentmodule:: esp32

:mod:`esp32` --- functionality specific to the ESP32
====================================================

.. module:: esp32
    :synopsis: functionality specific to the ESP32

The ``esp32`` module contains functions and classes specifically aimed at
controlling ESP32 modules.


Functions
---------

.. function:: mac_addr_len_get(type)

    Return the ESP-IDF MAC table entry length in bytes: 6, 8 or 2. A valid type
    unsupported by the current chip/SDK configuration returns 0. Use one of
    the ``ESP_MAC_*`` constants below. This query does not read, generate or
    cache an address.

    This function, ``read_mac()`` and ``iface_mac_addr_set()`` first convert
    *type* using MicroPython's ``mp_obj_get_int()`` rules. A successful
    conversion followed by a value outside the valid enum range raises
    ``ValueError``. Integer conversion overflow raises ``OverflowError``
    (for example, with ``1 << 100``); objects without integer conversion
    support, such as ``None``, raise ``TypeError``. Exceptions raised by a
    custom integer conversion method propagate unchanged. Conversion limits
    depend on the runtime implementation and need not cover the entire
    mathematical range of the machine integer type.

    A nonzero length does not imply that the board has the corresponding
    peripheral or that its driver is initialised. It also does not imply that
    a custom eFuse MAC has been programmed.

.. function:: read_mac(type)

    Return the ESP-IDF MAC address for *type* as ``bytes``. Use one of the
    ``ESP_MAC_*`` constants below. Addresses are in normal display order.
    This works independently of BLE5 and does not initialise a network driver.

    ESP-IDF returns an address from its MAC table, generating and caching
    interface addresses from the base MAC when needed. A previously set
    interface address overrides this derivation. The result can differ from
    the address currently used by a driver, for example after
    ``WLAN.config(mac=...)`` or when Bluetooth uses a random/private address.

    Known but unsupported types raise ``OSError``. Invalid type arguments
    follow the rules described under ``mac_addr_len_get()``. Reading an unset
    custom eFuse MAC can also raise ``OSError``.

.. function:: iface_mac_addr_set(mac, type)

    Set an address in the ESP-IDF MAC table, returning ``None``. *mac* must be
    a readable buffer with exactly the length required by *type*. An incorrect
    length raises ``ValueError``; SDK errors raise ``OSError``. Type argument
    validation follows the rules described under ``mac_addr_len_get()``.

    Call this before initialising the corresponding Wi-Fi, Bluetooth or
    Ethernet driver. Constructing a ``network.WLAN`` object already initialises
    Wi-Fi. This function does not update a running driver or an external
    controller, and disabling an interface does not necessarily deinitialise
    its driver. Use ``WLAN.config(mac=...)`` to change the Wi-Fi driver's MAC.

    Set ``ESP_MAC_BASE`` before any derived interface address is first read or
    generated. Changing the base does not invalidate cached interface addresses.
    A base MAC must be unicast; for a locally administered address, set bit
    ``0x02`` and clear bit ``0x01`` in its first byte.

    These settings modify RAM only, persist across MicroPython soft resets,
    and are lost on a hardware reset or deep-sleep restart. They do not write
    eFuse or NVS. ``ESP_MAC_EFUSE_FACTORY`` and ``ESP_MAC_EFUSE_CUSTOM`` cannot be
    set. Setting ``ESP_MAC_EFUSE_EXT`` overrides the cached extension only.

.. function:: derive_local_mac(mac)

    Return a six-byte locally administered address derived from the six-byte
    readable buffer *mac*, without modifying the input or the SDK MAC table.
    ESP-IDF sets bit ``0x02`` in the first byte. If it was already set, ESP-IDF
    also toggles bit ``0x04`` to produce a different address.

    The result is deterministic, does not guarantee uniqueness, and preserves
    the multicast bit. Supply a unicast source when a unicast result is needed.
    An incorrect length raises ``ValueError``.

.. function:: efuse_mac_get_default()

    Return the factory-programmed MAC directly from eFuse as ``bytes``. This
    bypasses the SDK MAC table without modifying it or initialising a driver.
    SDK errors raise ``OSError``. Validation follows the SDK's chip-specific
    rules and build configuration. On classic ESP32,
    ``CONFIG_ESP_MAC_IGNORE_MAC_CRC_ERROR=y`` allows CRC mismatches for both
    factory and custom MAC reads; these bindings do not enforce an additional
    CRC check.

    On chips with IEEE 802.15.4 support, the result is eight bytes: ESP-IDF
    inserts the actual two-byte eFuse extension between the first and last
    three bytes of the MAC-48. On other chips, the result is six bytes.
    ``read_mac(ESP_MAC_EFUSE_FACTORY)`` and
    ``mac_addr_len_get(ESP_MAC_EFUSE_FACTORY)`` still use a six-byte table entry.

    To recover MAC-48 from an eight-byte result *raw*, use
    ``raw[:3] + raw[5:]``, rather than taking its first six bytes.

.. function:: efuse_mac_get_custom()

    Return the custom MAC directly from eFuse as ``bytes``, with the same
    six/eight-byte layout as ``efuse_mac_get_default()``. If the SDK reports
    an unset address, a validation failure or another error, this function
    raises ``OSError`` without falling back to the factory MAC. Validation
    follows the SDK policy described under ``efuse_mac_get_default()``;
    the classic ESP32 version/CRC format does not apply to all chips.

    Both direct eFuse functions read without using the cached base/interface
    addresses or a cached ``ESP_MAC_EFUSE_EXT`` override. Neither writes eFuse.
    ``read_mac(ESP_MAC_EFUSE_CUSTOM)`` and its length query still use six bytes.

The following constants select the MAC type. Their presence does not imply
support on every chip or SDK configuration. In particular, local MAC APIs on
ESP32-P4 do not configure its external Wi-Fi/Bluetooth controller.

.. list-table:: MAC address types
    :header-rows: 1

    * - Constant
      - Length in bytes
    * - ``ESP_MAC_WIFI_STA``
      - 6
    * - ``ESP_MAC_WIFI_SOFTAP``
      - 6
    * - ``ESP_MAC_BT``
      - 6
    * - ``ESP_MAC_ETH``
      - 6
    * - ``ESP_MAC_IEEE802154``
      - 8; requires IEEE 802.15.4 hardware support
    * - ``ESP_MAC_BASE``
      - 6
    * - ``ESP_MAC_EFUSE_FACTORY``
      - 6; read only
    * - ``ESP_MAC_EFUSE_CUSTOM``
      - 6; read only
    * - ``ESP_MAC_EFUSE_EXT``
      - 2; requires IEEE 802.15.4 hardware support

For example, at startup before creating network interfaces::

    import esp32

    factory_mac = esp32.read_mac(esp32.ESP_MAC_EFUSE_FACTORY)
    local_mac = esp32.derive_local_mac(factory_mac)
    esp32.iface_mac_addr_set(local_mac, esp32.ESP_MAC_BASE)

On this port, ``machine.unique_id()`` continues to return the first six bytes
of the SDK's direct factory eFuse result. Its temporary buffer accommodates
the eight-byte SDK output on IEEE 802.15.4 chips, preserving existing
identifier values and lengths. SDK read errors raise ``OSError``.
On IEEE 802.15.4 chips, this identifier includes the extension field and is
neither the complete MAC-48 nor the complete EUI-64. Use the direct eFuse
functions above when the complete address is needed. Changes to the SDK MAC
table do not affect the identifier.

.. function:: pm_dump_locks()

    Return the ESP-IDF power-management lock dump as a string. For example,
    ``print(esp32.pm_dump_locks())`` shows each created lock's name, type,
    argument and current ``Active`` count. An active ``ESP_PM_NO_LIGHT_SLEEP``
    lock prevents automatic light sleep. This works without
    ``CONFIG_PM_PROFILING``; cumulative hold counts and durations require that
    separate SDK option. If power management is disabled, an ``OSError`` is
    raised.

    The output is diagnostic rather than an atomic snapshot: lock counts may
    change while it is produced. It does not show every reason sleep may be
    skipped, such as a busy task or a USB skip-sleep callback.

.. class:: PMLock(kind, *, name=None)

    Create an initially unacquired ESP-IDF power-management lock. *kind* is one
    of ``esp32.PM_NO_LIGHT_SLEEP``, ``esp32.PM_CPU_FREQ_MAX`` or
    ``esp32.PM_APB_FREQ_MAX``. These respectively prevent automatic light sleep,
    require the maximum configured CPU frequency, or require the SDK's maximum
    APB frequency mode. All three prevent automatic light sleep while held.
    CPU maximum refers to the PM configuration, not the chip's hardware limit;
    APB frequencies depend on the chip and PM configuration.

    The optional *name* is a string without embedded NUL characters, or ``None``.
    Its diagnostic prefix is copied for the lifetime of the lock: at most
    15 UTF-8 bytes, ending at a complete character. This avoids the SDK dump
    splitting a character when it truncates names. Long names can have the
    same displayed prefix.
    This API requires ``CONFIG_PM_ENABLE``, but neither BLE nor
    ``CONFIG_PM_PROFILING``. Creation raises ``OSError(EOPNOTSUPP)`` without PM.

    A lock supports context management: entering acquires it once and returns
    the same object; exiting releases it once without suppressing exceptions::

        lock = esp32.PMLock(esp32.PM_NO_LIGHT_SLEEP, name="sensor")
        try:
            with lock:
                # Perform an operation that must not enter automatic sleep.
                time.sleep_ms(100)
        finally:
            lock.deinit()

    This is a recursive power constraint, not a mutual-exclusion lock. Calls
    do not wait for another owner. Ordinary Python threads are serialized by
    the GIL; ISR use raises ``RuntimeError``. A coroutine may use a normal
    ``with`` block across ``await``; cancellation unwinds the context normally.

    Collection releases all remaining acquisitions and deletes the SDK lock.
    Soft reset finalises all locks after stopping Python threads. Use explicit
    cleanup because GC timing is unspecified, and a terminated task's lock can
    remain held if another object still references it. Do not call ``__del__``
    directly. Locks belonging to drivers are unaffected.

    Locks do not enable automatic sleep, change wakeup sources or prevent
    explicit ``machine.lightsleep()`` / ``machine.deepsleep()`` calls. Existing
    restrictions on manual sleep in automatic mode continue to apply. Releasing
    a lock after disabling automatic sleep does not re-enable it. The legacy
    ``machine.freq(hz)`` setter configures identical minimum and maximum CPU
    frequencies; the ESP32 range form can configure them separately. For sleep
    control alone, ``PM_NO_LIGHT_SLEEP`` is normally the appropriate choice.

    .. method:: acquire()

        Acquire once, returning ``None``. Acquisitions are counted and must be
        balanced by releases. Counter overflow raises ``OverflowError``.

    .. method:: release()

        Release once, returning ``None``. Raises ``RuntimeError`` if not held.
        Releasing the last user lock only permits sleep; other constraints may
        still prevent it.

    .. method:: deinit()

        Delete the SDK lock and return ``None``. Repeated calls are harmless.
        Raises ``OSError(EBUSY)`` while held. After deletion, acquiring,
        releasing or entering a context raises ``ValueError``.

.. function:: wake_on_touch(wake)

    Configure whether or not a touch will wake the device from sleep.
    *wake* should be a boolean value.

    .. note:: This is only available for boards that have touch sensor support.

.. function:: wake_on_ulp(wake)

    Configure whether or not the Ultra-Low-Power co-processor can wake the
    device from sleep. *wake* should be a boolean value.

    .. note:: This is only available for boards that have ULP coprocessor support.

    Automatic light sleep supports FSM ULP wakeup. RISC-V/LP-core ULP wakeup
    requires manual sleep: the supported IDF versions cannot individually
    disable all its triggers without clearing other drivers' wakeup sources.
    Enabling automatic sleep with this configuration, or enabling ULP wakeup
    while automatic sleep is active, raises ``OSError(EOPNOTSUPP)``.

.. function:: wake_on_ext0(pin, level)

    Configure how EXT0 wakes the device from sleep.  *pin* can be ``None``
    or a valid Pin object.  *level* should be ``esp32.WAKEUP_ALL_LOW`` or
    ``esp32.WAKEUP_ANY_HIGH``.

    .. note:: This is only available for boards that have ext0 support.

.. function:: wake_on_ext1(pins, level)

    Configure how EXT1 wakes the device from sleep.  *pins* can be ``None``
    or a tuple/list of valid Pin objects.  *level* should be ``esp32.WAKEUP_ALL_LOW``
    or ``esp32.WAKEUP_ANY_HIGH``.

    .. note:: This is only available for boards that have ext1 support.

.. function:: wake_on_gpio(pins, level)

    Configure how GPIO wakes the device from sleep.  *pins* can be ``None``
    or a tuple/list of valid Pin objects.  *level* should be ``esp32.WAKEUP_ALL_LOW``
    or ``esp32.WAKEUP_ANY_HIGH``.

    .. note:: Some boards don't support waking on GPIO from deep sleep,
       on those boards, the pins set here can only be used to wake from light sleep.

The EXT0, EXT1 and GPIO wakeup settings are applied by manual sleep and by
automatic light sleep enabled through
``machine.freq(min_freq_hz, max_freq_hz, True)``.  Changes made while automatic
sleep is enabled take effect immediately.  Disabling automatic
sleep preserves the settings for the next manual sleep or re-enable; a soft
reset clears them.  Use ``wake_on_ext0(pin=None)`` or
``wake_on_ext1(pins=[])`` / ``wake_on_gpio(pins=[])`` to remove a source.
For EXT1 and GPIO, ``pins=None`` keeps the existing pin set.

These functions configure level-based wakeup, not a Python interrupt callback.
Ordinary ``Pin.irq(handler=..., trigger=...)`` registrations now automatically
configure wakeup during automatic light sleep; no ``wake=`` argument is
needed. Configuring an explicit sleep wakeup source on the same pin is rejected
while automatic sleep is enabled, including when enabling it with an existing
conflict. The automatic IRQ adapter requires PM sleep callbacks. It uses digital
GPIO wakeup when that peripheral domain is retained, or EXT1 for valid RTC wakeup
inputs when ``CONFIG_PM_POWER_DOWN_PERIPHERAL_IN_LIGHT_SLEEP`` is enabled.
Unsupported inputs raise ``OSError``. Where EXT1 has a shared polarity, the
fallback accepts only one ordinary IRQ input and no explicit EXT1 input. Where
EXT1 supports a separate polarity per pin, distinct explicit EXT1 inputs can
coexist. Temporary EXT1 inputs are removed after every sleep attempt, preserving
the explicit configuration. This does not enable peripheral powerdown by default.
It does not extend ordinary IRQ handling to manual or deep sleep.

During automatic sleep, edge notifications are inferred from sampled changes;
short pulses returning to the initial level can be missed. Notifications may
coalesce and are not an exact edge count. Level IRQs notify once per observed
active interval, rearming after the inactive level is observed. Handler execution
is scheduled, with no hard real-time guarantee. Use ``asyncio.ThreadSafeFlag``
to notify a coroutine. Disabling automatic sleep restores the original IRQ
trigger and ordinary scheduling, including repeated level interrupts.

Wakeup resources installed by this port are tracked separately from the saved
user configuration and the temporary IRQ wakeup inputs. Known conflicts are
validated before replacing a working configuration. EXT1 updates remove only
the inputs owned by this port. Native drivers must not reconfigure the same
inputs concurrently. No UART, radio or external peripheral is required.
Manual sleep clears all SDK wakeup sources and resets the saved EXT1 input set
before installing its configuration, so disabled inputs are not re-enabled by
the incremental EXT1 API.

``machine.wake_pins()`` continues to return GPIO numbers in a tuple, including
conversion from RTC IO indices on IDF 6.1. In automatic mode its SDK reads are
protected from another automatic sleep attempt. This is saved SDK wakeup status,
not an IRQ event queue or proof that the latest automatic sleep succeeded.
The automatic IRQ adapter does not use it to synthesize callbacks.

GPIO wakeup shares the pin's interrupt trigger setting. EXT wakeup
pins should be dedicated digital inputs, not shared with RTC peripherals or
application-managed hold settings.  The port restores their digital function
after light sleep.  Deep-sleep wakeup restarts the interpreter.
Removing GPIO wakeup also restores its previous sleep input/output and selection
settings.

The name ``WAKEUP_ALL_LOW`` denotes all selected EXT1 pins low on the original
ESP32; other EXT1 targets use any selected pin low.  GPIO wakeup uses any selected
pin low.  Pin validity follows the target SDK.  On H2, GPIO8--14 can be used for
external EXT1 wakeup; GPIO7 is not led out for this purpose.

.. function:: gpio_deep_sleep_hold(enable)

    Configure whether non-RTC GPIO pin configuration is retained during
    deep-sleep mode for held pads. *enable* should be a boolean value.

    .. note:: This is only available on ESP32, ESP32-C2, ESP32-C3, ESP32-S2, and ESP32-S3.

.. function:: raw_temperature()

    Read the raw value of the internal temperature sensor, returning an integer.

.. function:: gc_heap_reserve([nbytes])

    Get or set the internal RAM headroom for automatic MicroPython heap growth.
    This function is available on all ESP32 targets. With no argument, return
    the current budget in bytes. With an argument, set the budget and return
    ``None``. Zero disables the limit and restores the normal ESP-IDF allocation
    policy. A negative value raises ``ValueError``; an integer too large for a
    signed machine word raises ``OverflowError``. Invalid arguments leave the
    budget unchanged.

    When the budget is nonzero, new heap regions preferentially use PSRAM
    available to ESP-IDF's normal allocator. Internal RAM is used only up to
    the smaller of its largest free block and its free total minus the budget.
    A failed PSRAM allocation cannot fall back to internal RAM without this
    check. PSRAM space does not count towards the internal RAM budget.

    The setting affects future heap growth only. It does not shrink existing
    Python heap regions or allocate an exclusive pool for Bluetooth. A budget
    larger than the current free internal RAM is allowed and prevents further
    growth into internal RAM. Python can continue using its existing heap and
    available PSRAM, but may raise ``MemoryError`` sooner.

    This is a best-effort policy: allocator overhead, fragmentation and
    concurrent ESP-IDF allocations can still cause native allocation failures.
    The budget covers internal memory available to the normal allocator
    (``MALLOC_CAP_DEFAULT | MALLOC_CAP_INTERNAL``), not memory reserved by
    ESP-IDF for specialised allocations such as DMA.

    The default is zero on all ESP32 targets, so no headroom is reserved unless
    configured. Boards can override ``MICROPY_GC_SPLIT_HEAP_AUTO_RESERVE`` at build
    time. Both soft and hardware resets restore that default; the initial
    Python heap allocation is unchanged. Nothing is written to NVS.

    Set the budget early in ``boot.py``, before importing large modules::

        import esp32
        esp32.gc_heap_reserve(48 * 1024)
        print(esp32.gc_heap_reserve())  # 49152

.. function:: idf_heap_info(capabilities)

    Returns information about the ESP-IDF heap memory regions. One of them contains
    the MicroPython heap and the others are used by ESP-IDF, e.g., for network
    buffers and other data. This data is useful to get a sense of how much memory
    is available to ESP-IDF and the networking stack in particular. It may shed
    some light on situations where ESP-IDF operations fail due to allocation failures.

    The capabilities parameter corresponds to ESP-IDF's ``MALLOC_CAP_XXX`` values but the
    two most useful ones are predefined as `esp32.HEAP_DATA` for data heap regions and
    `esp32.HEAP_EXEC` for executable regions as used by the native code emitter.

    The return value is a list of 4-tuples, where each 4-tuple corresponds to one heap
    and contains: the total bytes, the free bytes, the largest free block, and
    the minimum free seen over time.

    Example after booting::

        >>> import esp32; esp32.idf_heap_info(esp32.HEAP_DATA)
        [(240, 0, 0, 0), (7288, 0, 0, 0), (16648, 4, 4, 4), (79912, 35712, 35512, 35108),
         (15072, 15036, 15036, 15036), (113840, 0, 0, 0)]

    .. note:: Free IDF heap memory in the `esp32.HEAP_DATA` region is available
       to be automatically added to the MicroPython heap to prevent a
       MicroPython allocation from failing. However, the information returned
       here is otherwise *not* useful to troubleshoot Python allocation
       failures. :func:`micropython.mem_info()` and :func:`gc.mem_free()` should
       be used instead:

       The "max new split" value in :func:`micropython.mem_info()` output
       corresponds to the largest free block of ESP-IDF heap that could be
       automatically added on demand to the MicroPython heap.
       It takes the current :func:`gc_heap_reserve` budget into account.

       The result of :func:`gc.mem_free()` is the total of the current "free"
       and "max new split" values printed by :func:`micropython.mem_info()`.

.. function:: idf_task_info()

    Returns information about running ESP-IDF/FreeRTOS tasks, which include
    MicroPython threads. This data is useful to gain insight into how much time
    tasks spend running or if they are blocked for significant parts of time,
    and to determine if allocated stacks are fully utilized or might be reduced.

    ``CONFIG_FREERTOS_USE_TRACE_FACILITY=y`` must be set in the board
    configuration to make this method available. Additionally configuring
    ``CONFIG_FREERTOS_GENERATE_RUN_TIME_STATS=y`` and
    ``CONFIG_FREERTOS_VTASKLIST_INCLUDE_COREID=y`` is recommended to be able to
    retrieve the total and per-task runtime and the core ID respectively.

    The return value is a 2-tuple where the first value is the total runtime,
    and the second a list of tasks. Each task is a 7-tuple containing: the task
    ID, name, current state, priority, runtime, stack high water mark, and the
    ID of the core it is running on. Runtime and core ID will be None when the
    respective FreeRTOS configuration option is not enabled.

    .. note:: For an easier to use output based on this function you can use the
       `utop library <https://github.com/micropython/micropython-lib/tree/master/micropython/utop>`_,
       which implements a live overview similar to the Unix ``top`` command.

.. function:: bt_controller_mem_release()

    .. note:: This function is only present on the original ESP32 chip.

    Permanently disables all :mod:`Bluetooth <bluetooth>` functionality until the
    next :ref:`hard_reset`. Must be called when Bluetooth is not in use.

    This function frees around 40KB of RAM (not all contiguous).

Flash partitions
----------------

This class gives access to the partitions in the device's flash memory and includes
methods to enable over-the-air (OTA) updates.

.. class:: Partition(id, block_size=4096, /)

    Create an object representing a partition.  *id* can be a string which is the label
    of the partition to retrieve, or one of the constants: ``BOOT`` or ``RUNNING``.
    *block_size* specifies the byte size of an individual block.

.. classmethod:: Partition.find(type=TYPE_APP, subtype=0xff, label=None, block_size=4096)

    Find a partition specified by *type*, *subtype* and *label*.  Returns a
    (possibly empty) list of Partition objects. Note: ``subtype=0xff`` matches any subtype
    and ``label=None`` matches any label.

    *block_size* specifies the byte size of an individual block used by the returned
    objects.

.. method:: Partition.info()

    Returns a 6-tuple ``(type, subtype, addr, size, label, encrypted)``.

.. method:: Partition.readblocks(block_num, buf)
            Partition.readblocks(block_num, buf, offset)
.. method:: Partition.writeblocks(block_num, buf)
            Partition.writeblocks(block_num, buf, offset)
.. method:: Partition.ioctl(cmd, arg)

    These methods implement the simple and :ref:`extended
    <block-device-interface>` block protocol defined by
    :class:`vfs.AbstractBlockDev`.

.. method:: Partition.set_boot()

    Sets the partition as the boot partition.

    .. note:: Do not enter :func:`deepsleep<machine.deepsleep>` after changing
       the OTA boot partition, without first performing a hard
       :func:`reset<machine.reset>` or power cycle. This ensures the bootloader
       will validate the new image before booting.

.. method:: Partition.get_next_update()

    Gets the next update partition after this one, and returns a new Partition object.
    Typical usage is ``Partition(Partition.RUNNING).get_next_update()``
    which returns the next partition to update given the current running one.

.. classmethod:: Partition.mark_app_valid_cancel_rollback()

    Signals that the current boot is considered successful.
    Calling ``mark_app_valid_cancel_rollback`` is required on the first boot of a new
    partition to avoid an automatic rollback at the next boot.
    This uses the ESP-IDF "app rollback" feature with "CONFIG_BOOTLOADER_APP_ROLLBACK_ENABLE"
    and  an ``OSError(-261)`` is raised if called on firmware that doesn't have the
    feature enabled.
    It is OK to call ``mark_app_valid_cancel_rollback`` on every boot and it is not
    necessary when booting firmware that was loaded using esptool.

Constants
~~~~~~~~~

.. data:: Partition.BOOT
          Partition.RUNNING

    Used in the `Partition` constructor to fetch various partitions: ``BOOT`` is the
    partition that will be booted at the next reset and ``RUNNING`` is the currently
    running partition.

.. data:: Partition.TYPE_APP
          Partition.TYPE_DATA

    Used in `Partition.find` to specify the partition type: ``APP`` is for bootable
    firmware partitions (typically labelled ``factory``, ``ota_0``, ``ota_1``), and
    ``DATA`` is for other partitions, e.g. ``nvs``, ``otadata``, ``phy_init``, ``vfs``.

.. data:: HEAP_DATA
          HEAP_EXEC

    Used in `idf_heap_info`.


.. _esp32.PCNT:

PCNT
----

This class provides access to the ESP32 hardware support for pulse counting.
There are 8 pulse counter units, with id 0..7.

See the :ref:`machine.Counter <machine.Counter>` and
:ref:`machine.Encoder <machine.Encoder>` classes for simpler and portable
abstractions of common pulse counting applications. These classes are
implemented as thin Python shims around :class:`PCNT`.

.. class:: PCNT(id, *, ...)

    Returns the singleton PCNT instance for the given unit ``id``.

    Keyword arguments are passed to the ``init()`` method as described
    below.

.. method:: PCNT.init(*, ...)

    (Re-)initialise a pulse counter unit. Supported keyword arguments are:

      - ``channel``: see description below
      - ``pin``: the input Pin to monitor for pulses
      - ``rising``: an action to take on a rising edge - one of
        ``PCNT.INCREMENT``, ``PCNT.DECREMENT`` or ``PCNT.IGNORE`` (the default)
      - ``falling``: an action to take on a falling edge (takes the save values
        as the ``rising`` argument).
      - ``mode_pin``: ESP32 pulse counters support monitoring a second pin and
        altering the behaviour of the counter based on its level - set this
        keyword to any input Pin
      - ``mode_low``: set to either ``PCNT.HOLD`` or ``PCNT.REVERSE`` to
        either suspend counting or reverse the direction of the counter (i.e.,
        ``PCNT.INCREMENT`` behaves as ``PCNT.DECREMENT`` and vice versa)
        when ``mode_pin`` is low
      - ``mode_high``: as ``mode_low`` but for the behaviour when ``mode_pin``
        is high
      - ``filter``: set to a value 1..1023, in ticks of the 80MHz clock, to
        enable the pulse width filter
      - ``min``: set to the minimum level of the counter value when
        decrementing (-32768..-1) or 0 to disable
      - ``max``: set to the maximum level of the counter value when
        incrementing (1..32767) or 0 to disable
      - ``threshold0``: sets the counter value for the
        ``PCNT.IRQ_THRESHOLD0`` event (see ``irq`` method)
      - ``threshold1``: sets the counter value for the
        ``PCNT.IRQ_THRESHOLD1`` event (see ``irq`` method)
      - ``value``: can be set to ``0`` to reset the counter value

    The hardware initialisation is done in stages and so some of the keyword
    arguments can be used in groups or in isolation to partially reconfigure a
    unit:

      - the ``pin`` keyword (optionally combined with ``mode_pin``) can be used
        to change just the bound pin(s)
      - ``rising``, ``falling``, ``mode_low`` and ``mode_high`` can be used
        (singly or together) to change the counting logic - omitted keywords
        use their default (``PCNT.IGNORE`` or ``PCNT.NORMAL``)
      - ``filter`` can be used to change only the pulse width filter (with 0
        disabling it)
      - each of ``min``, ``max``, ``threshold0`` and ``threshold1`` can
        be used to change these limit/event values individually; however,
        setting any will reset the counter to zero (i.e., they imply
        ``value=0``)

    Each pulse counter unit supports two channels, 0 and 1, each able to
    monitor different pins with different counting logic but updating the same
    counter value. Use ``channel=1`` with the ``pin``, ``rising``, ``falling``,
    ``mode_pin``, ``mode_low`` and ``mode_high`` keywords to configure the
    second channel.

    The second channel can be used to configure 4X quadrature decoding with a
    single counter unit::

        pin_a = Pin(2, Pin.INPUT, pull=Pin.PULL_UP)
        pin_b = Pin(3, Pin.INPUT, pull=Pin.PULL_UP)
        rotary = PCNT(0, min=-32000, max=32000)
        rotary.init(channel=0, pin=pin_a, falling=PCNT.INCREMENT, rising=PCNT.DECREMENT, mode_pin=pin_b, mode_low=PCNT.REVERSE)
        rotary.init(channel=1, pin=pin_b, falling=PCNT.DECREMENT, rising=PCNT.INCREMENT, mode_pin=pin_a, mode_low=PCNT.REVERSE)
        rotary.start()

.. method:: PCNT.value([value])

    Call this method with no arguments to return the current counter value.

    If the optional *value* argument is set to ``0`` then the counter is
    reset (but the previous value is returned). Read and reset is not atomic and
    so it is possible for a pulse to be missed. Any value other than ``0`` will
    raise an error.

.. method:: PCNT.irq(handler=None, trigger=PCNT.IRQ_ZERO)

    ESP32 pulse counters support interrupts on these counter events:

      - ``PCNT.IRQ_ZERO``: the counter has reset to zero
      - ``PCNT.IRQ_MIN``: the counter has hit the ``min`` value
      - ``PCNT.IRQ_MAX``: the counter has hit the ``max`` value
      - ``PCNT.IRQ_THRESHOLD0``: the counter has hit the ``threshold0`` value
      - ``PCNT.IRQ_THRESHOLD1``: the counter has hit the ``threshold1`` value

    ``trigger`` should be a bit-mask of the desired events OR'ed together. The
    ``handler`` function should take a single argument which is the
    :class:`PCNT` instance that raised the event.

    This method returns a callback object. The callback object can be used to
    access the bit-mask of events that are outstanding on the PCNT unit.::

        def pcnt_irq(pcnt):
            flags = pcnt.irq().flags()
            if flags & PCNT.IRQ_ZERO:
               # reset
            if flags & PCNT.IRQ_MAX:
               # overflow...
            ... etc

        pcnt.irq(handler=pcnt_irq, trigger=PCNT.IRQ_ZERO | PCNT.IRQ_MAX | ...)

    **Note:** Accessing ``irq.flags()`` will clear the flags, so only call it
    once per invocation of the handler.

    The handler is called with the MicroPython scheduler and so will run at a
    point after the interrupt. If another interrupt occurs before the handler
    has been called then the events will be coalesced together into a single
    call and the bit mask will indicate all events that have occurred.

    To avoid race conditions between a handler being called and retrieving the
    current counter value, the ``value()`` method will force execution of any
    pending events before returning the current counter value (and potentially
    resetting the value).

    Only one handler can be in place per-unit. Set ``handler`` to ``None`` to
    disable the event interrupt.

.. Note::
    ESP32 pulse counters reset to *zero* when reaching the minimum or maximum
    value. Thus the ``IRQ_ZERO`` event will also trigger when either of these
    events occurs.

See the :ref:`machine.Counter <machine.Counter>` and
:ref:`machine.Encoder <machine.Encoder>` classes for simpler abstractions of
common pulse counting applications.

.. _esp32.RMT:

RMT
---

The RMT (Remote Control) module, specific to the ESP32, was originally designed
to send and receive infrared remote control signals. However, due to a flexible
design and very accurate (as low as 12.5ns) pulse generation, it can also be
used to transmit or receive many other types of digital signals::

    import esp32
    from machine import Pin

    r = esp32.RMT(pin=Pin(18), resolution_hz=10000000)
    r  # RMT(pin=18, source_freq=80000000, resolution_hz=10000000, idle_level=0)

    # To apply a carrier frequency to the high output
    r = esp32.RMT(pin=Pin(18), resolution_hz=10000000, tx_carrier=(38000, 50, 1))

    # The channel resolution is 100ns (1/resolution_hz)
    r.write_pulses((1, 20, 2, 40), 0)  # Send 0 for 100ns, 1 for 2000ns, 0 for 200ns, 1 for 4000ns

The input to the RMT module is an 80MHz clock (in the future it may be able to
configure the input clock but, for now, it's fixed). ``resolution_hz`` determines
the resolution of the RMT channel. The numbers specified in ``write_pulses`` are
multiplied by the resolution to
define the pulses.

So, in the example above, the resolution is resolution is (1/10Mhz) = 100ns.
Since the ``start`` level is 0 and toggles with each number, the bitstream is
``0101`` with durations of [100ns, 2000ns, 100ns, 4000ns].

For more details see Espressif's `ESP-IDF RMT documentation.
<https://docs.espressif.com/projects/esp-idf/en/latest/api-reference/peripherals/rmt.html>`_.

.. Warning::
   The current MicroPython RMT implementation lacks some features, most notably
   receiving pulses. RMT should be considered a
   *beta feature* and the interface may change in the future.


.. class:: RMT(channel, *, pin=None, resolution_hz=10000000, clock_div=None, idle_level=False, num_symbols=48|64, tx_carrier=None)

    This class provides access to one of the eight RMT channels. *channel* is
    optional and a dummy parameter for backward compatibility. *pin* is required
    and configures which Pin is bound to the RMT channel.
    *resolution_hz* defines the resolution/unit of the samples.
    For example, 1,000,000 means the unit is microsecond. The pulse widths can
    assume values up to *RMT.PULSE_MAX*, so the resolution should be selected
    accordingly to the signal to be transmitted.
    *clock_div* (deprecated) is equivalent to *resolution_hz*, but expressed as
    a clock divider that divides the source clock (80MHz) to the RMT
    channel allowing the resolution to be specified. Either *clock_div* and
    *resolution_hz* may be supplied, but not both.
    *num_symbols* specifies the
    RMT buffer allocated for this channel (minimum 48 or 64, depending on chip), from a small pool of
    symbols (192 to 512, depending on chip) that are shared by all channels. This buffer does not limit the
    size of the pulse train that you can send, but bigger buffers reduce the
    CPU load and the potential of glitches/imprecise pulse lengths. *idle_level* specifies
    what level the output will be when no transmission is in progress and can
    be any value that converts to a boolean, with ``True`` representing high
    voltage and ``False`` representing low.

    To enable the transmission carrier feature, *tx_carrier* should be a tuple
    of three positive integers: carrier frequency, duty percent (``0`` to
    ``100``) and the output level to apply the carrier to (a boolean as per
    *idle_level*).

.. classmethod:: RMT.source_freq()

    Returns the source clock frequency. Currently the source clock is not
    configurable so this will always return 80MHz.

.. method:: RMT.clock_div()

    Return the clock divider. Note that the channel resolution is
    ``1 / (source_freq / clock_div)``. (Method deprecated. The value may
    not be faithful if resolution was supplied as *resolution_hz*.)

.. method:: RMT.wait_done(*, timeout=0)

    Returns ``True`` if the channel is idle or ``False`` if a sequence of
    pulses started with `RMT.write_pulses` is being transmitted. If the
    *timeout* keyword argument is given then block for up to this many
    milliseconds for transmission to complete. Timeout of -1 blocks until
    transmission is complete (and blocks forever if loop is enabled).

.. method:: RMT.loop(enable_loop)

    Configure looping on the channel. *enable_loop* is bool, set to ``True`` to
    enable looping on the *next* call to `RMT.write_pulses`. If called with
    ``False`` while a looping sequence is currently being transmitted then the
    transmission will stop. (Method deprecated by `RMT.loop_count`.)

.. method:: RMT.loop_count(n)

    Configure looping on the channel. *n* is int. Affects the *next* call to
    `RMT.write_pulses`. Set to ``0`` to disable looping, ``-1`` to enable
    infinite looping, or a positive number to loop for a given number of times.
    If *n* is changed, the current transmission is stopped.

    Note: looping for a finite number of times is not supported by all flavors
    of ESP32.

.. method:: RMT.active([boolean])

    If called without parameters, returns *True* if there is an ongoing transmission.

    If called with parameter *False*, stops the ongoing transmission.
    This is useful to stop an infinite transmission loop.
    The current loop is finished and transmission stops.
    The object is not invalidated, and the RMT channel is again enabled when a new
    transmission is started.

    Calling with parameter *True* does not restart transmission. A new transmission
    should always be initiated by *write_pulses()*.

.. method:: RMT.deinit()

    Release all RMT resources and invalidate the object. All subsequent method
    calls will raise OSError. Useful to free RMT resources without having to wait
    for the object to be garbage-collected.

.. method:: RMT.write_pulses(duration, data=True)

    Begin transmitting a sequence. There are three ways to specify this:

    **Mode 1:** *duration* is a list or tuple of durations. The optional *data*
    argument specifies the initial output level. The output level will toggle
    after each duration.

    **Mode 2:** *duration* is a positive integer and *data* is a list or tuple
    of output levels. *duration* specifies a fixed duration for each.

    **Mode 3:** *duration* and *data* are lists or tuples of equal length,
    specifying individual durations and the output level for each.

    Durations are in integer units of the channel resolution (as
    described above), between 1 and ``PULSE_MAX`` units. Output levels
    are any value that can be converted to a boolean, with ``True``
    representing high voltage and ``False`` representing low.

    If transmission of an earlier sequence is in progress then this method will
    block until that transmission is complete before beginning the new sequence.

    If looping has been enabled with `RMT.loop`, the sequence will be
    repeated indefinitely. Further calls to this method will block until the
    end of the current loop iteration before immediately beginning to loop the
    new sequence of pulses. Looping sequences longer than 126 pulses is not
    supported by the hardware.

.. staticmethod:: RMT.bitstream_rmt([value])

    Configure RMT usage in the `machine.bitstream` implementation.

    If *value* is ``True``, bitstream tries to use RMT if possible. If *value*
    is ``False``, bitstream sticks to the bit-banging implementation.

    If no parameter is supplied, it returns the current state. The default state
    is ``True``.

.. staticmethod:: RMT.bitstream_channel([value])

    *This function is deprecated and will be replaced by `RMT.bitstream_rmt()`.*

    Passing in no argument will return ``1`` if RMT was enabled for the `machine.bitstream`
    feature, and ``None`` otherwise.

    Passing any non-negative integer argument is equivalent to calling ``RMT.bitstream_rmt(True)``.

    .. note:: In previous versions of MicroPython it was necessary to use this function to assign
              a specific RMT channel number for the bitstream, but the channel number is now assigned
              dynamically.

Constants
---------

.. data:: RMT.PULSE_MAX

   Maximum integer that can be set for a pulse duration.

Ultra-Low-Power co-processor
----------------------------

This class gives access to the Ultra Low Power (ULP) co-processor on the ESP32,
ESP32-S2 and ESP32-S3 chips.

.. warning::

    This class does not provide access to the RISCV ULP co-processor available
    on the ESP32-S2 and ESP32-S3 chips.

.. class:: ULP()

    This class provides access to the Ultra-Low-Power co-processor.

.. method:: ULP.set_wakeup_period(period_index, period_us)

    Set the wake-up period.

.. method:: ULP.load_binary(load_addr, program_binary)

    Load a *program_binary* into the ULP at the given *load_addr*.

.. method:: ULP.run(entry_point)

    Start the ULP running at the given *entry_point*.


Constants
---------

.. data:: esp32.WAKEUP_ALL_LOW
          esp32.WAKEUP_ANY_HIGH

   Selects the wake level for pins.

Non-Volatile Storage
--------------------

This class gives access to the Non-Volatile storage managed by ESP-IDF. The NVS is partitioned
into namespaces and each namespace contains typed key-value pairs. The keys are strings and the
values may be various integer types, strings, and binary blobs. The driver currently only
supports 32-bit signed integers and blobs.

.. warning::

    Changes to NVS need to be committed to flash by calling the commit method. Failure
    to call commit results in changes being lost at the next reset.

.. class:: NVS(namespace)

    Create an object providing access to a namespace (which is automatically created if not
    present).

.. method:: NVS.set_i32(key, value)

    Sets a 32-bit signed integer value for the specified key. Remember to call *commit*!

.. method:: NVS.get_i32(key)

    Returns the signed integer value for the specified key. Raises an OSError if the key does not
    exist or has a different type.

.. method:: NVS.set_blob(key, value)

    Sets a binary blob value for the specified key. The value passed in must support the buffer
    protocol, e.g. bytes, bytearray, str. (Note that esp-idf distinguishes blobs and strings, this
    method always writes a blob even if a string is passed in as value.)
    Remember to call *commit*!

.. method:: NVS.get_blob(key, buffer)

    Reads the value of the blob for the specified key into the buffer, which must be a bytearray.
    Returns the actual length read. Raises an OSError if the key does not exist, has a different
    type, or if the buffer is too small.

.. method:: NVS.erase_key(key)

    Erases a key-value pair.

.. method:: NVS.commit()

    Commits changes made by *set_xxx* methods to flash.

.. _esp32.LDO:

Low Dropout Voltage Regulator (LDO)
-----------------------------------

This class gives access to the Low Dropout Voltage Regulator (LDO) on the ESP32P4 chip.

For more details see Espressif's `ESP-IDF LDO documentation.
<https://docs.espressif.com/projects/esp-idf/en/stable/esp32p4/api-reference/peripherals/ldo_regulator.html>`_.

.. class:: LDO(channel, voltage_mv, adjustable=False)

    Create an object providing access to the Low Dropout Voltage Regulator for a given LDO *channel*.

    Supported keyword arguments:

      - *voltage_mv*: The voltage value to be set to the LDO channel, in millivolts
      - *adjustable*: (Optional): Whether the LDO channel is adjustable, and the voltage can be updated by `adjust_voltage`

.. method:: LDO.adjust_voltage(voltage_mv)

    Adjust the voltage of the LDO channel.

.. method:: LDO.release()

    Release the LDO channel, disabling its voltage output. Create a new LDO object to re-enable the output.
