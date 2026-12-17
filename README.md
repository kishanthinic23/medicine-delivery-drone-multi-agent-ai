# Medicine Delivery Drone – Multi-Agent AI Simulation

## Overview
This project demonstrates a collaborative Multi-Agent AI system built using **n8n** to simulate medicine delivery planning using drones.

The system uses specialized AI agents to evaluate simulated delivery requests, validate locations, select available drones, review proposed plans, and flag high-risk requests for human review.

**This project is strictly a simulation and does not control real drones or authorize actual medicine delivery.**

## Objectives
- Validate delivery locations.
- Evaluate simulated drone availability.
- Generate delivery plans using an AI Planner Agent.
- Review plans using an AI Critic Agent.
- Revise rejected plans with a bounded revision loop.
- Store and retrieve previous simulated delivery records.
- Flag high-risk requests for human review.
- Generate a final simulation report.

## Technologies Used
- n8n – Workflow automation
- Google Gemini – AI model
- Multi-Agent AI architecture
- Data Tables – Simulation memory
- GitHub – Version control

## System Architecture
1. Customer Request
2. Location Validation
3. Drone Availability Check
4. Drone Planner Agent
5. Drone Plan Critic
6. Critic Decision
7. Revision Counter and Maximum Revision Check
8. Simulation Approval
9. Memory Storage and Retrieval
10. High-Risk Human Review
11. Final Simulation Report

## Key Features
- AI-based simulated planning
- Critic-based plan evaluation
- Bounded revision mechanism
- Historical simulation memory
- Human review for high-risk requests
- Location validation and rejection

## Workflow File
The exported n8n workflow JSON is available in this repository.

## Disclaimer
This project is developed for educational and demonstration purposes only. All drone operations and medicine delivery decisions are simulated. It does not authorize or perform real-world drone flights or medicine transportation.

## Author
Kishanthini C
