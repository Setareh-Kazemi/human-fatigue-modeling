## Title
 
**Predictive Modeling of Physical (Localized) Fatigue and Recovery for Human Workers**
 
--- 
 
## Project Members:  
Will be posted after publication.
 
---
## Objective:
 
In this document all the data related to the associated paper entitled "Predictive Modeling of Physical (Localized) Fatigue and Recovery for Human Workers" are provided. The main objective of this research is gaining a better understanding of fatigue and recovery dynamics during manual material handling (MMH) operations in a simulated warehousing environment. 
 
---
## Introduction of the Experiment and Data:
Data used in this study is driven from an experiment conducted to assess the fatigue accumulation of **upper limb fatigue** in a repetitive overhead load lifting task. The experiment was conducted with four different conditions, with varying: (a) **task weights:** 1.5 and 2.5 kg, and (b) **task paces:** 5, 10, and 15 bpm. The four conditions are based on the following combinations of pace and weights: 
 
- 5 bpm - 2.5 kg,   
- 10 bpm - 2.5 kg,   
- 15 bpm - 2.5 kg, and   
- 15 bpm - 1.5 kg 
 
The four conditions are not a full factorial design: 1.5 kg was tested only at 15 bpm.
 
Seventeen participants were recruited. Data from Participants 11, 12, and 14 are included in this repository for completeness but were not used in the associated paper, because they did not complete all four sessions or their data were not valid for analysis. We recommend using the remaining 14 participants (IDs 1–10, 13, 15, 16, 17; 7 male and 7 female) for any analysis, which gives 56 sessions and 168 work periods. Participants completed four laboratory sessions, each separated by at least three days to minimize carryover fatigue effects. The order of the conditions was randomized across participants.
 
Each session comprised up to three work periods of over-shoulder order picking, each lasting at most 45 minutes, separated by two rest breaks scheduled to last 15 minutes. **A participant who reached exhaustion (self-reported maximum fatigue score) before 45 minutes ended the work period early and began the break early, so work-period lengths vary across participants and conditions.** Work periods completed in full are treated as right-censored for the exhaustion event in the associated paper. In the 14 analyzed participants, 55 of the 168 work periods (33%) ended early because of exhaustion and 113 were completed in full; nine of the 14 participants had at least one early ending. A demonstration of the different stages of the experiment task is shown in the below figure.
 
Before beginning, participants sat quietly for five minutes and then performed a brief shoulder warm-up using a dumbbell, including lateral and frontal raises. Each session began with a baseline measurement of maximum voluntary isometric contraction (MVIC) of the right shoulder (Picture 1). During work periods, MVIC was measured every nine minutes, and a final MVIC test was taken at the end of every work period. When a period ended early because of exhaustion, this final test was taken immediately after the participant stopped. MVIC was not measured during rest breaks. For each measurement, participants stood before a force gauge dynamometer (Mark-10, Mark-10 Corporation, Copiague, NY) with the shoulder flexed at 90&deg;, and exerted maximum upward force on the device strap for six seconds. These measurements are referred to as "muscle strength" measurements throughout. Verbal cues were provided at the start and end of each measurement.
 
The picking task was paced using a metronome. On each beep, participants used their right hand to retrieve a bottle from a box at shoulder height and transfer it to a box at waist height (Pictures 2 and 3), resting the arm between beeps. After five bottles were transferred, the waist-height box was lowered to a conveyor at knee height (Picture 4). The facilitator tracked the pace of the movement using a metronome, recorded the RPE every 5 minutes, during both work periods and rest breaks, using the [Borg 0-10 Ratings of Perceived Exertion (RPE) Scale](https://my.clevelandclinic.org/health/articles/17450-rated-perceived-exertion-rpe-scale), reminded the participant to take the MVIC measurement every 9 minutes, and returned the full box back to the top shelf at the end of each round (Picture 5). 
 
![Image of workstation](figures/Simulated_Workstation.png)
 
---
## Dataset Summary:
 
The summary below is for the 14 analyzed participants (56 sessions, 168 work periods).
 
| Group | Variables | Sampling | Coverage | Records |
|---|---|---|---|---|
| Participant | Gender, age, height, body mass, waist and hip circumference, BMI | One per participant | -- | 14 |
| Task | Load (1.5, 2.5 kg), pace (5, 10, 15 bpm), session index (1--4) | One per session | -- | 56 sessions |
| RPE | Borg CR-10 rating (0--10) | Every 5 min | Work and rest | 1,693 |
| MVIC | Shoulder flexion force (N) | Every 9 min; after an early ending, the final test was taken immediately after the participant stopped | Work only | 902 |
| IMU | Tri-axial accelerometer, gyroscope, magnetometer at the wrist, upper arm, and trunk (27 channels) | 100 Hz, continuous | Work and rest | Raw files |
 
The three data streams are asynchronous: the IMU is continuous, RPE is reported every 5 minutes including during breaks, and MVIC is measured only during work periods. Use [changepoints.csv](data/changepoints.csv) to align them (see below).
 
---
## Data Files: 
 
In the [**data**](data) folder below files can be found:
   1. [Participants_Anthropometrics.xlsx](data/Participants_Anthropometrics.xlsx): In this file the anthropometrics of participants are saved including their: gender, age, height(cm), weight(kg), waist circumference (cm), hip circumference (cm), and body mass index (BMI).
   2. [NIOSH_Experiment_Settings.xlsx](data/NIOSH_Experiment_Settings.xlsx): In the sheet "For analysis" of this file the random order of task conditions (combinations of load and pace) are assigned to different participants. This file is later used in the analysis to understand what task condition was performed in each session of the experiment. 
   3. [changepoints.csv](data/changepoints.csv): In this file the changepoints identifying the start and end of each work and break period in Unix time format are provided. CP1 shows the timestamp the experiment starts, CP2 the timestamp the first work period ends and the first break starts, CP3 the timestamp the first break ends and the second work period starts, CP4 the timestamp the second work period ends and the second break starts, CP5 the timestamp the second break ends and the third work period starts, and CP6 the timestamp the experiment ends. **Because a work period ends early when the participant reaches exhaustion, CP2, CP4, and CP6 can occur before the scheduled 45 minutes of work have elapsed, and the following break starts at that time.** Use these changepoints, rather than a fixed schedule, to align the IMU signals with the RPE and MVIC measurements. NA values mean that the experiment was not conducted and no data is available for that unique subject session combination.
   4. [full_sensor_data](data/full_sensor_data) folder includes the [IMU_raw_data.md](data/IMU_raw_data.md): This markdown provides the link to access the large raw IMU and RPE data for download, along with the full description of its content. Data for all work periods and rest breaks are available through these files.
   5. The [python_data](data/python_data): This folder contains supporting documentation for the Python version of the dataset, including a markdown file that provides the download link and a detailed description of the data structure. The dataset is organized as a dictionary with three components: `ts_data` (IMU sensor data, RPE, and activity labels per participant-session), `anthro_clean` (participant demographic and anthropometric data), and `experiment_settings` (load and pace conditions per session). This Python version includes only the first 45 minutes of each session (the first work period). Data for all work periods and rest breaks are available through the full raw data files described in item 4.
   6. The [max_strength](data/max_strength.csv) file contains five columns: ID (subject identifier), Session, Period (the work period, 1–3, during which the strength measurement was taken), Time (in minutes since the start of the first work period), and max_strength (the peak force recorded from the dynamometer, in N, representing the maximum voluntary isometric contraction of the right shoulder). The file includes the scheduled tests (every 9 minutes during work periods) and the final test taken at the end of every work period. When a period ended early because of exhaustion, the final test occurs between scheduled test times.
 
---
## Figures:
 
The [figures](figures) folder contains `Simulated_Workstation.png` (the workstation image above) and one figure of fatigue and sensor trajectories for each participant (all 14 analyzed participants are included). Each figure shows the four load–pace conditions, with the following rows:
 
   - **MVIC ratio:** MVIC divided by the first MVIC of the session.
   - **RPE:** Borg CR-10 rating.
   - **Upper-arm movement:** the standard deviation of the upper-arm accelerometer magnitude in 1-minute epochs (mg), shown on the same clock as the RPE and MVIC measurements.
 
Time is measured from the first MVIC of a session. Work periods are labeled W1–W3 and rest breaks R1–R2 (shaded). Dotted vertical lines mark work periods that ended early because of exhaustion. MVIC is not measured during breaks, so dashed lines connect the last test before and the first test after each break. "End" is the time of the last RPE or MVIC measurement.

### Representative example (participants 9 and 15)

The figure below shows participant 9 (male) and participant 15 (female) across the four load–pace conditions. These two participants were selected because their figures include both work periods that were completed in full and work periods that ended early because of exhaustion.

![Representative fatigue and recovery trajectories for participants 9 and 15](figures/fig_paper_timeline_2.png)

How to read the figure:

- **Rows:** MVIC ratio, RPE, and upper-arm movement (see the row definitions above).
- **Columns:** the four load–pace conditions. Panel (a) is participant 9 (male) and panel (b) is participant 15 (female).
- **Work and rest:** W1–W3 are the work periods and R1–R2 are the rest breaks (shaded). Time is measured from the first MVIC of a session.
- **Early endings:** dotted vertical lines mark work periods that ended early because of exhaustion. For example, participant 15 stopped early in all three work periods at 2.5 kg and 5 bpm, whereas participant 9 completed the first work period in every condition.
- **Asynchronous measurements:** MVIC is not measured during breaks, so dashed lines connect the last test before and the first test after each break. RPE is recorded throughout work and rest, and upper-arm movement is continuous.
- **"End":** the time of the last RPE or MVIC measurement in a session.
 
---
## Data Considerations and Known Limitations:
 
- Excluded participants: Participants 11, 12, and 14 did not complete all four sessions or had data that were not valid for analysis, and were not used in the associated paper. Subjects 11 and 14 completed only one and two sessions, respectively.
- Endogenous break timing: because a work period ends when the participant reaches exhaustion, break timing depends on the participant's own fatigue. Conclusions apply to the assigned conditions, not to fixed work–rest schedules.
- Measurement: MVIC is a voluntary maximal effort that itself fatigues the muscle, and RPE and the exhaustion decision are self-reported.
- IMU sensor orientation: In some sessions, IMU sensors were inadvertently mounted in a flipped orientation along the Z-axis. As no systematic documentation of these instances was maintained, affected sessions were identified post-hoc through signal analysis. For the samples listed below, the signs of all X- and Y-axis signals must be reversed to correct for this flipping:
 
   - Trunk sensor: Subject 16 (all sessions), Subject 15 (Session 3: 2.5 kg–15 bpm)
   - Upper arm sensor: Subject 16 (Session 2: 1.5 kg–15 bpm), Subject 15 (Sessions 1: 1.5 kg–15 bpm and 2: 2.5 kg–10 bpm), Subject 13 (Sessions 3: 1.5 kg–15 bpm and 4: 2.5 kg–15 bpm)
   - Wrist sensor: Subject 16 (Session 2: 1.5 kg–15 bpm), Subject 9 (Session 1: 2.5 kg–5 bpm)
 
Researchers are encouraged to independently process the raw sensor signals and cross-validate these findings before use.
 
---
 
