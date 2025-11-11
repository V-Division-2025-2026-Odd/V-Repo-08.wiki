| Sl. No | Questions | Answers | Objectives | Functions | Constraints |
|--------|----------|---------|-----------|----------|-------------|
| 1 | Should the bot solve a real problem? | Yes, it must detect obstacles and avoid them | Yes | Yes | - |
| 2 | What is the maximum size of the bot? | Below 1.5 × 1.5 × 1.5 ft | - | - | Yes |
| 3 | Can the bot work without internet? | Yes, it works fully offline | Yes | Yes | - |
| 4 | Continuous working duration? | Minimum 2–3 hours | - | - | Yes |
| 5 | Command handling capacity? | Fully automatic, no manual commands | Yes | Yes | - |
| 6 | Can the bot detect presence/activity? | Yes, it detects obstacles using ultrasonic sensor | - | Yes | - |
| 7 | How should the bot respond? | By changing direction and raising a flag | Yes | Yes | - |
| 8 | Response time? | Immediate reaction (no delay) | Yes | Yes | - |
| 9 | Estimated cost? | Under ₹2000 | - | - | Yes |
| 10 | Portability requirement? | Yes, portable and lightweight | Yes | - | - |
| 11 | Alerts or notifications? | Visual flag movement to show obstacle detected | Yes | Yes | - |
| 12 | Movable or stable? | Robot is movable | Yes | - | - |
| 13 | Decision-making level? | Pre-programmed logic only, not AI | Yes | Yes | Yes |
| 14 | Automatic or manual? | Fully automatic | Yes | - | - |
| 15 | Environment support? | Indoor smooth surface | Yes | - | Yes |
| 16 | Interaction type? | Physical movement feedback (flag) | Yes | Yes | - |
| 17 | How does the bot engage users? | Shows mechanical flag movement when detecting obstacles | Yes | Yes | - |


3.1 OBJECTIVES

To create a simple and low-cost autonomous robot

Detect obstacles using ultrasonic sensor

Avoid collision by reversing and turning

Raise flag using gear mechanism to visually indicate obstacle detection

Fully automatic operation without internet

Beginner-friendly design, easy to build & operate

3.2 CONSTRAINTS

Budget must be under ₹2000

Size must be under 1.5 × 1.5 ft

Must run minimum 2–3 hours continuously

Fully offline (no internet required)

Works best on flat indoor surfaces

Simple pre-programmed logic (not AI-driven)

3.3 FUNCTIONS

Moves forward autonomously

Detects obstacles using ultrasonic sensor

Stops, reverses, and turns to avoid object

Raises and lowers flag using servo + gear mechanism

Indicates obstacle detection visually

Restarts movement after avoiding obstacle

3.4 PROBLEM DEFINITION

The goal is to design and build a low-cost autonomous obstacle-avoiding robot that uses an ESP32 and an ultrasonic sensor to detect objects and change direction without user input.
The bot also includes a gear-based flag mechanism that raises the flag whenever an obstacle is detected, providing a visual response.
The system should be portable, operate offline, work continuously for 2–3 hours, and stay within a ₹2000 budget.
The robot will follow pre-programmed logic, be easy to operate, and function smoothly on indoor surfaces.