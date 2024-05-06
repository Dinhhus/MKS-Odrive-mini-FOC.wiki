* Quay 10 vòng   odrv0.axis0.controller.input_pos = 10
* odrv0.axis0.config.startup_closed_loop_control = True
* odrv0.save_configuration()
* odrv0.reboot()
* dump_errors(odrv0)
* odrv0.axis0.motor.config.pre_calibrated = True
* odrv0.axis0.requested_state = AXIS_STATE_FULL_CALIBRATION_SEQUENCE
* odrv0.axis0.config.turns_per_step = 1/624


