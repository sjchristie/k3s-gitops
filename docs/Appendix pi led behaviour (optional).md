
## 1. Goal

Make the LEDs on a Raspberry Pi show something useful. The red LED is the power LED (`PWR`) and the green is the activity LED (`ACT`). With USB boot, the green LED often sits solid. This appendix makes them blink.

Run these steps on each Pi, after you can log in. The tag **[CP]** means the control plane Pi and **[WRK]**: mean worker node. 

For a worker, run the same steps on it.

## 2. Steps

### Step 1: Try it for the current boot

Run in **[DEV]**:

```bash
ssh "$CP_NODE_NAME"
```

to run in **[WRK]**:

```bash
ssh "$WORKER_NAME"
```


Run in both **[CP]** and **[WRK]**:

```bash
ls /sys/class/leds/

cat /sys/class/leds/ACT/trigger
```

The active trigger is the one in `[brackets]`. Change the triggers:

Run in **[CP]**:

```bash
echo cpu | sudo tee /sys/class/leds/ACT/trigger

echo heartbeat | sudo tee /sys/class/leds/PWR/trigger
```

This lasts until the next reboot.

### Step 2: Make it permanent

The two lines go under the `[all]` heading in `/boot/firmware/config.txt`. The block below saves a copy of the file in your home folder first. If the two lines are already in the file it does nothing. Otherwise it adds them directly after the **last** `[all]` heading, so they belong to that section. If the file has no `[all]` heading, it adds the heading and the two lines at the end. It then shows the lines around the change.

Run in **[CP]**:

```bash
CONFIG=/boot/firmware/config.txt

cp "$CONFIG" ~/config.txt.bak

if grep -q "act_led_trigger" "$CONFIG"; then
  echo "already set: nothing changed"
else
  N=$(grep -n '^\[all\]' "$CONFIG" | tail -n 1 | cut -d: -f1)
  if [ -n "$N" ]; then
    sudo sed -i "${N}a dtparam=act_led_trigger=cpu\ndtparam=pwr_led_trigger=heartbeat" "$CONFIG"
  else
    printf '\n[all]\ndtparam=act_led_trigger=cpu\ndtparam=pwr_led_trigger=heartbeat\n' | sudo tee -a "$CONFIG" > /dev/null
  fi
fi

grep -n -B1 -A3 "act_led_trigger" "$CONFIG"
```

Expected: the two `dtparam` lines, with `[all]` just above them (or the first line of the block is `[all]`). Then reboot. Run in **[CP]**:

```bash
sudo reboot
```

### Step 3: Fallback if `config.txt` has no effect

Create `/etc/tmpfiles.d/leds.conf` with these two lines, then reboot. Run in **[CP]**:

```bash
sudo tee /etc/tmpfiles.d/leds.conf > /dev/null <<'EOF'
w /sys/class/leds/ACT/trigger - - - - cpu
w /sys/class/leds/PWR/trigger - - - - heartbeat
EOF
cat /etc/tmpfiles.d/leds.conf
sudo reboot
```

## 3. Notes

The red LED is partly controlled by firmware, so the green one is the one you can reliably change. Once the red LED is not solid, do not rely on it to confirm the Pi has power.

## 4. Checkpoint

- [ ] After a reboot, the green LED blinks with CPU activity
- [ ] `cat /sys/class/leds/ACT/trigger` shows `[cpu]`

## 5. If it fails

|Symptom|Fix|
|---|---|
|The LED setting is ignored after a reboot|Use the `tmpfiles` fallback in step 3|
|`/sys/class/leds/ACT` does not exist|Run `ls /sys/class/leds/` and use the names it lists|
|The red LED does not change|Expected: it is partly controlled by firmware. Change only the green one|