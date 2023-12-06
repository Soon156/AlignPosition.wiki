# Config Explanation
> The Config file can be found in the AppData folder

* 'camera': 0, # User camera index
* 'rest': 60, # Time for break reminder
* 'idle': 0.1, # Idle time to stop use time counter when the user does not exist in camera view (min)
* 'bad_posture': 3, # Notification time when user maintaining in bad posture (min)
* 'input_idle' = 30, # Idle time for activity input (keyboard/mouse) when the camera is not available, same use as idle(sec)
* 'camera_attr': 0, # Switch between cv2 function (0 - `cv2.CAP_DSHOW` 1 - `cv2.CAP_MSMF`)
* 'detection_method': 0, # Switch between detection (0 - Camera, 1 - Activity)
* 'confident_lvl': 0.4, # Confident level for posture determination (Closer to 0 is Good Posture, 1 is Bad)
* 'notifications': True, # Allow notification for break remind
* 'background': True, # Allow app to run in the background
* 'app_tracking': False, # Allow app to track app/program use time
* 'overlay': "Right", # Direction of the overlay window (Left, Right)
* 'overlay_enable': True, # Enable of the overlay window
* 'auto': False, # Allow the app to start when window startup
* 'monitoring': True, # To start the monitoring automatically when the app is started (Cannot be disabled when parental control is enabled)
* 'theme' = 1, # Switch Theme (1 - light, 0 - dark)
* 'init': True, # Show notification when the user is the first time using the application
* 'model' = Full, # The type of pose landmark MediaPipe provide (Lite, Full)
* 'check_update' = Yes, # To allowed application updated (Yes, No, {current_version} (when skip version is choose))
* 'dev': False  # Show preview window of camera
