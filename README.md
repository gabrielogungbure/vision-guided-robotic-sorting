# Vision-Guided Robotic Sorting System for Automated Food Quality Inspection

Research repository accompanying the MSc project **Vision-Guided Robotic Sorting System for Automated Food Quality Inspection Using a Collaborative Robot and Machine Vision**.

The project investigated a collaborative-robotics workflow for inspecting and sorting baked products using a Universal Robots UR5e, OnRobot Eyes machine vision, OpenCV image processing, a Siemens S7-1200 PLC and WinCC HMI.

> **Repository status:** Initial research scaffold. This repository currently contains project documentation and structure, not the original executable project files. Add only verified project-specific material that you are authorised to publish.

## Project at a glance

- **Robot:** Universal Robots UR5e
- **Vision:** OnRobot Eyes with OpenCV-based image processing
- **End effector:** Soft gripper (confirm exact model and configuration)
- **PLC:** Siemens S7-1200
- **HMI:** Siemens WinCC
- **Test products:** 10 scones and 10 iced fairy cakes
- **Inspection attributes:** Breakage, size, colour and shape
- **Reported detection performance:** More than 85%; the original evaluation protocol and metrics still need to be documented.

## System overview

The intended workflow is:
1. Acquire an image of a product using the machine-vision setup.
2. Process the image and assess the defined quality attributes.
3. Make the inspection result available to the automation sequence.
4. Coordinate the robot, gripper and PLC-controlled process.
5. Present relevant process information through the HMI.

See `docs/` for the project overview, system architecture, hardware configuration and methodology.

## Reproducibility

Before presenting the reported detection performance as a reproducible benchmark, document the evaluation protocol, sample counts per class, defect definitions, metric calculations, confusion matrix and test conditions.

## IP and third-party materials

Do not upload vendor installers, licence files, credentials, private network details, proprietary manuals, confidential workplace material or any university/third-party material without permission. Confirm ownership and publication rights before adding a licence or distributing code, diagrams, photographs or datasets.

## Author

**Gabriel Ogungbure**  
MSc Automation, Control & Robotics, Sheffield Hallam University
