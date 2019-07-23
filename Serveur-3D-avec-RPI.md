

# Préférez utiliser le système de fichier f2fs 

* Objectif : obtenir un maximum de vitesse d'accès sur la carte SD

* [howto_ext4_to_f2fs_root_partition_raspi](http://whitehorseplanet.org/gate/topics/documentation/public/howto_ext4_to_f2fs_root_partition_raspi.html)


# Octoprint (also using a Raspberry Pi)
* Download : http://octoprint.org/
* Tutoriaux : http://www.tested.com/tech/3d-printing/464412-setting-3d-print-server-printrbot-simple-metal-using-octopi/
 * Tutoriel installer OctoPrint avec extinction automatique de l'imprimante 3D (Heliox)
(https://www.youtube.com/watch?v=jDdAI6LJ_cU&feature=youtu.be)

# Klipper

Nous utilisons maintenant klipper qu'il faut installer et compiler sur la raspberry pi.

 * [Klipper](https://github.com/KevinOConnor/klipper)

 * [Installer Klipper](https://github.com/KevinOConnor/klipper/blob/master/docs/Installation.md)

 * [Tuto installation et configuration de Klipper par lesimprimantes3d.fr](https://www.lesimprimantes3d.fr/forum/topic/20330-tuto-installer-et-configurer-klipper/)

 * Klipper has several compelling features:

High precision stepper movement. Klipper utilizes an application processor (such as a low-cost Raspberry Pi) when calculating printer movements. The application processor determines when to step each stepper motor, it compresses those events, transmits them to the micro-controller, and then the micro-controller executes each event at the requested time. Each stepper event is scheduled with a precision of 25 micro-seconds or better. The software does not use kinematic estimations (such as the Bresenham algorithm) - instead it calculates precise step times based on the physics of acceleration and the physics of the machine kinematics. More precise stepper movement translates to quieter and more stable printer operation.

Best in class performance. Klipper is able to achieve high stepping rates on both new and old micro-controllers. Even an old 8bit AVR micro-controller can obtain rates over 175K steps per second. On more recent micro-controllers, rates over 500K steps per second are possible. Higher stepper rates enable higher print velocities. The stepper event timing remains precise even at high speeds which improves overall stability.

Klipper supports printers with multiple micro-controllers. For example, one micro-controller could be used to control an extruder, while another controls the printer's heaters, while a third controls the rest of the printer. The Klipper host software implements clock synchronization to account for clock drift between micro-controllers. No special code is needed to enable multiple micro-controllers - it just requires a few extra lines in the config file.

Configuration via simple config file. There's no need to reflash the micro-controller to change a setting. All of Klipper's configuration is stored in a standard config file which can be easily edited. This makes it easier to setup and maintain the hardware.

Portable code. Klipper works on ARM, AVR, and PRU based micro-controllers. Existing "reprap" style printers can run Klipper without hardware modification - just add a Raspberry Pi. Klipper's internal code layout makes it easier to support other micro-controller architectures as well.

Simpler code. Klipper uses a very high level language (Python) for most code. The kinematics algorithms, the G-code parsing, the heating and thermistor algorithms, etc. are all written in Python. This makes it easier to develop new functionality.

Klipper uses an "iterative solver" to calculate precise step times from simple kinematic equations. This makes porting Klipper to new types of robots easier and it keeps timing precise even with complex kinematics (no "line segmentation" is needed).
(https://github.com/KevinOConnor/klipper/blob/master/docs/Features.md)

 * How to flash the Printrboard (revision F)
PDF link : (https://drive.google.com/file/d/1Vdz23OBARICM-vG-93YMg2JaBa5ySn9t/view?usp=sharing)

Références:
(https://bilbycnc.freshdesk.com/support/solutions/articles/3000053237-re-flashing-the-firmware-printrbot-)
(http://www.printrbottalk.com/wiki/index.php?title=Firmware_Update)

 * G-Codes with Klipper
(https://github.com/KevinOConnor/klipper/blob/master/docs/G-Codes.md)

 * les configs Klipper pour els différentes imprimantes
(https://github.com/KevinOConnor/klipper/tree/master/config)

 * Issues on-going
(https://github.com/KevinOConnor/klipper/issues)



# Installation de Repetier-server (anciennement)

[Tutorial Installation de Repetier-server sur rpi2](https://electronicgeektips.wordpress.com/tutorial-step-by-step-installation-of-repetier-server-on-raspberry-pi-2/)