# Yichen Wu

I'm a software engineer based in Metro Vancouver. At DaoAI, I work on a filmmaking platform, building AI agents and the backend services they rely on.

Most of my recent work has been around model integrations, agent execution, and making long-running AI workflows more reliable. Outside of work, I build open-source tools for developers.

[Portfolio](https://yichenwu.dev) · [Resume](https://yichenwu.dev/resume.pdf) · [LinkedIn](https://www.linkedin.com/in/yichen-wu-198951234/) · [Email](mailto:yichenwujob@gmail.com)

## Open Source Projects

- **Argus** helps coding agents test web apps like a QA engineer. They follow real user workflows and try edge cases, while Argus independently verifies suspected bugs before they’re reported. [Demo](https://yichenwu.dev/projects/argus) · [Source](https://github.com/chriswu727/argus)
- **AgentDetox** helps protect coding agents from persistent prompt injection and memory poisoning. It flags suspicious changes to agent memory, instructions, and skills so developers can review and undo them. [Demo](https://yichenwu.dev/projects/agentdetox) · [Source](https://github.com/chriswu727/agentdetox)
- **memBrain** is an experimental long-term memory engine for AI agents, inspired by how humans form memories, recall past experiences, and update their understanding over time. *In development.* [Source](https://github.com/chriswu727/memBrain)
- **Myth Atlas** is an interactive exploration of striking parallels between myths from different cultures, from great floods to the destruction and rebirth of the world. [Live site](https://myth-atlas.vercel.app/en) · [Source](https://github.com/chriswu727/myth-atlas)

## Professional Experience

### DaoAI Robotics

I work on a generative filmmaking platform used by thousands of people, with support for more than 10 model providers.

- **AI Platform:** I integrated language, image, video, and audio models through shared APIs and improved how our gateway handles provider errors. I also made it safe to retry generation requests after a disconnect without starting the same job twice.
- **SuperAgent:** I owned the agent side of SuperAgent from the first web prototype through the desktop release. I built the logic for planning shots, using tools, editing footage with Python scripts, and remembering user preferences.
- **Director:** I built the agent loop and 40+ typed tools for a collaborative editing canvas, with PostgreSQL for conversation state and Redis Streams for real-time updates.
- **Video Analytics:** I built 20+ processing nodes and optimized tracking performance for a deployment handling 48 live camera streams.

### SageArk

I built Python APIs around a career recommendation model for university students and developed the company website in Next.js, with automated deployments on AWS.

## Background & Tech Stack

MS Computer Engineering, Northwestern · BS Computer Engineering, UIUC · AWS Certified Solutions Architect – Associate

Python, TypeScript, FastAPI, PostgreSQL, Redis, Celery, React, Next.js, Docker, Kubernetes, AWS
