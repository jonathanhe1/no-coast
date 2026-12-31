<!-- No Coast | 2026-12-30 | Public preview and rider guide -->
# No Coast

Choose from **120 workouts** and **seven four-week plans**, or ride at a fixed wattage. In ERG mode, your Bluetooth smart trainer adjusts resistance to match each interval’s target. Ride offline without an account or subscription.

**[Download No Coast for Mac](https://github.com/jonathanhe1/no-coast/releases/latest/download/No-Coast.dmg)** · v1.5.1 preview · macOS 14 or later · Apple silicon and Intel

## Install the preview

Open the disk image, drag **No Coast** to **Applications** and open it there. This preview has no Developer ID signature or Apple notarization. If macOS can’t verify it, follow [Apple’s guidance](https://support.apple.com/en-us/102445). Use **System Settings → Privacy & Security → Open Anyway** only if you trust the download and are sure it hasn’t been altered.

**Trainer compatibility.** An earlier build was tested on one Wahoo KICKR of unknown generation. The ramp test, automatic restart, recovery control and other trainer configurations have only been tested in simulation. Run the two-minute trainer check before your first workout.

![No Coast ride view with simulated power, the next interval and a workout chart](ride.png)

*A simulated sweet spot workout. Press M to switch to the floating mini bar.*

![Mini bar showing power, target, cadence and interval time](mini.png)

## Your first ride

To try a workout without a trainer, choose **Preview**. It simulates power and cadence, skips the countdown sounds and leaves your history and plan unchanged.

1. **Connect Trainer.** Close other apps controlling the trainer, pedal to wake it, allow Bluetooth and select your trainer.
2. **Run Trainer Check.** Pedal steadily for two minutes at 60 → 80 → 100 → 60 W. Look for **Power followed both steps** and confirmation that ERG ended.
3. **Set FTP.** Enter your functional threshold power in watts. At 200 W FTP, a 70% interval calls for 140 W. Unsure of yours? Try **Ride at Fixed Watts** or the **FTP Ramp Test**.
4. **Choose a workout.** Filter by length, zone, level or type, then select **Start Workout**. Three beeps count down to the next interval. Press **↑ / ↓** to adjust the effort or **M** for compact controls.

**Next time.** Wake your trainer and choose **Reconnect Trainer**. To reconnect when the app opens, enable **Reconnect to this trainer when No Coast opens** in the Trainer panel after pairing. You still choose when to start the workout.

**Ramp test.** After a five-minute warmup, the target rises by 10 W (Light) or 20 W (Standard) every minute. Ride continuously. When you can’t hold your cadence, choose **End Test** or stop pedaling. With enough readings, No Coast estimates FTP at 75% of your best measured minute. You choose whether to apply it.

**Plans and imports.** Pick a four-week plan and a start date. The ride dates are suggestions. To import your own timed, FTP-based cycling workout, press **⌘O** in **Workouts** and select a `.zwo` file. Timed text cues are skipped.

**Alternatives.** Open a workout and choose **Alternatives** to see shorter, longer, easier or same-duration rides in the same training zone when available. For example, swap the hour-long Sweet spot 2 × 14 for the 45-minute Sweet spot 2 × 12. If a plan date appears, only that day changes. Choose **Restore** before finishing the ride to undo the swap.

## Ride controls and results

| What you see | What it means |
| --- | --- |
| **Power** and **Target** | Power comes from your trainer. Target is the requested wattage. A dash means no fresh reading. |
| **Power data stopped** | More than seven seconds without power pauses the workout, even with auto-pause off. Stop pedaling, check the trainer, reconnect and choose **Resume** when ready. |
| **Auto-paused** | By default, six consecutive seconds at zero watts pause the ride. Even at the start, pedal at 50+ rpm for about three seconds to resume. If the timer stays stopped, choose **Resume**. |
| **Paused** | After **Pause** or **Space**, stop pedaling, then spin steadily for about three seconds. Press **Esc** or choose **Stay Paused** to keep the timer stopped. Use **Space** or **Resume** to unlock it, or after a reconnect, Mac sleep or 15 minutes away. |
| **Recover 60s** | Press **R** or use the button in either view to add a minute of easy spinning. Choose **End Recovery** or press **→** to return early. Your interval resumes where you left off. Resistance builds gradually as you pedal. Trainer checks and ramp tests have fixed schedules. |
| **Partial** in History | Skipping an interval or choosing **Finish → Finish & Save** early saves your work without completing the planned ride. Ride time counts whole active seconds, excluding pauses and skipped time. |

**Settings → Appearance** switches between Dark and Light. The mini bar follows your choice. The solid line always shows measured power during a real ride. The dashed line shows the target. You can also turn off sounds, auto-pause or auto-resume in **Settings**.

**Workout Results** compares the ride with the most recent saved attempt at that workout. **On Target** shows the share of measured seconds within 5% of the live target. **Planned Work** compares measured power with the workout at the original intensity, up to the prescribed watts each second. Skipped and unfinished seconds earn no credit. Missing readings can widen the result into a range. Added recovery counts toward ride time and total work, but stays out of both scores.

## Calories and work

**Est. Calories** uses the planned power and duration before a ride. During a ride, the full window and Mini Bar show a running estimate from measured power. Your results and **History** use the same readings. Pauses and skipped time add nothing. A long gap in power data can make the estimate low.

**Why do the numbers match?** Work in kilojoules (kJ) measures energy at the pedals. Your body also uses energy that becomes heat. The [cycling rule of thumb](https://www.trainerroad.com/kj-to-calories-calculator) is about one food calorie (kcal) per kJ of work. For example, an hour at 200 W produces 720 kJ, or roughly 720 kcal. Individual efficiency varies.

## Ride files and Strava

Rides and settings stay on your Mac by default. In **History**, compare intervals and best efforts or choose **Power CSV** for individual readings. **Export TCX** saves a ride file with the workout name, timestamps, power, cadence and speed where available. You can [upload it to Strava manually](https://www.strava.com/upload/select).

<details>
<summary><strong>Optional Strava auto-sync</strong> · Off by default, untested with a live account</summary>

[Strava requires a subscription](https://developers.strava.com/docs/getting-started/) to create a personal API app.

1. [Create your app](https://www.strava.com/settings/api) and set **Authorization Callback Domain** to `localhost`.
2. In **Settings → Connect Strava**, enter the Client ID and Client secret. Choose **Connect with Strava** and approve uploads in your browser. No Coast saves credentials in Mac Keychain. Never share your secret.
3. Once connected, new rides with positive average power upload automatically when saved, including early finishes and ramp tests. Past rides, previews and trainer checks are excluded. Strava’s privacy settings apply.

If an upload is uncertain, check Strava before uploading manually. **Disconnect Strava** stops sync and clears pending uploads.

</details>

## Connection help

No Coast looks for Bluetooth Fitness Machine Service (FTMS) with target power control and power readings. Older KICKRs can also use Wahoo’s Bluetooth control protocol. A power meter alone cannot control resistance. ANT+ and Wi-Fi control are unsupported.

- **Trainer missing.** Check **System Settings → Privacy & Security → Bluetooth**. Cancel a connection to an old trainer, wake yours and choose **Scan for Trainers**.
- **Power appears but resistance stays flat.** Close other trainer apps and end any bike computer session controlling the trainer. Check firmware in the manufacturer’s app, close it, reconnect and repeat **Run Trainer Check**.
- **Resistance feels wrong or ERG release is unconfirmed.** Stop pedaling. Check the trainer before resuming. For a KICKR, see [Wahoo’s connection guide](https://support.wahoofitness.com/hc/en-us/articles/4407140869906-Cannot-connect-KICKR-to-an-app-or-device).

## Report a Bug

Choose **Help → Report a Bug** or use the button in **Settings**. Your email app opens a draft with the No Coast and macOS versions. Describe what happened, what you expected and how to repeat it. Include the trainer model if relevant. Review it before sending. No ride files, logs or credentials are attached.

If you can’t open the app, [email a bug report](mailto:jonh@hiendaccents.com?subject=No%20Coast%20bug%20report) or [open a public issue](https://github.com/jonathanhe1/no-coast/issues). Leave out personal data and credentials.

This repository hosts releases and issue reports. The source code is private.
