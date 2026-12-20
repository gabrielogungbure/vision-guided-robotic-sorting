# Vision-Guided Robotic Sorting System for Automated Food Quality Inspection

Research repository accompanying the MSc project **Vision-Guided Robotic Sorting System for Automated Food Quality Inspection Using a Collaborative Robot and Machine Vision**.

The project investigated a collaborative-robotics workflow for inspecting and sorting baked products using a Universal Robots UR5e, OnRobot Eyes machine vision, OpenCV image processing, a food-grade soft gripper, a Siemens S7-1200 PLC and WinCC SCADA/HMI.

> **Repository status:** Public research and project-information repository. This repository is not an open-source software release. It does not contain the original executable project files or grant a general licence to reuse the underlying implementation.

## Published research

The project has resulted in the following peer-reviewed publication:

**Ogungbure, G.; Ilo, B.; Zhang, H.** “A Vision-Guided Collaborative Robotic Framework with Conveyor Tracking and PLC/SCADA Supervision for Quality Inspection and Sorting of Baked Goods.” *Electronics* **2026**, 15(24), 5868.

- DOI: [10.3390/electronics15245868](https://doi.org/10.3390/electronics15245868)
- Published: 14 December 2026
- Article licence: Creative Commons Attribution 4.0 International (CC BY 4.0), as specified by the publisher.

See [PUBLICATION.md](PUBLICATION.md) for the full citation and the distinction between the article licence and the separate project implementation.

## Project at a glance

- **Robot:** Universal Robots UR5e
- **Vision:** Externally mounted OnRobot Eyes 2.5D camera
- **End effector:** OnRobot SG-b-H food-grade soft gripper with Quick Tool Changer
- **PLC:** Siemens S7-1200
- **Supervisory interface:** Siemens WinCC
- **Test products:** Sultana scones and iced fairy cakes
- **Inspection scenarios:** Breakage, surface burning, similar scone varieties and icing-colour separation
- **Reported detection accuracy:** 95–96% in three scenarios and approximately 75% in the dark-product/dark-belt scenario. See the paper for metric definitions, test conditions and limitations.

## System overview

The research integrates machine vision, collaborative robotic manipulation, encoder-based conveyor tracking, PLC sequencing and SCADA supervision. The cell was evaluated using commercially purchased baked goods under the experimental conditions described in the published paper.

The repository provides a public-facing overview and publication record. It is not intended to provide a complete build guide or a downloadable copy of the implementation.

## Intellectual property and access

This repository is provided for research discovery, attribution and citation. **No general open-source licence is granted to the underlying project software, robot programmes, PLC/HMI project files, unpublished datasets, or other implementation materials by this repository.**

The published journal article is separately available under CC BY 4.0. That article licence applies to the article and material covered by the publisher's licence; it does not automatically extend to separate source code, project files, datasets or other materials.

The intended rights position is that Gabriel Ogungbure retains ownership of the IP he created, subject to applicable agreements, the rights of collaborators and third parties, and Sheffield Hallam University's applicable academic and research-use rights. See [LICENSE-AND-IP.md](LICENSE-AND-IP.md).

Do not upload vendor installers, licence files, credentials, private network details, proprietary manuals, confidential workplace material or any university/third-party material without permission.

## Repository contents

This repository contains project and research documentation. It does not currently contain the original executable implementation. Any future release of code, datasets, detailed diagrams or other technical materials will be considered separately and may require written permission or a separate access agreement.

## Citation

If you refer to the research, please cite the published article using the details in [PUBLICATION.md](PUBLICATION.md).

## Author

**Gabriel Ogungbure**  
MSc Automation, Control & Robotics, Sheffield Hallam University
