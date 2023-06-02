Mostly used for FBC tuners during scanning.

- You should change in Tvheadend (in Advanced Settings):<br>
  --> Do not forget to '_Enable_' the SAT>IP Frontend of SatPI in TvHeadend
  - **Grace period** to 50 sec
  - **Timeout (seconds)** to 50 sec
  - **Maximum PIDs** to 20
  - **Send full PLAY cmd** not checked
- In SatPI you can adjust in the frontend tab:
  - **Wait On Tuning Lock Timeout (ms)** to 3500
