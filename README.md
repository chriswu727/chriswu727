# Yichen Wu

I'm a software engineer based in Metro Vancouver. At DaoAI, I work on a filmmaking platform, building AI agents and the backend services they rely on.

Most of my recent work has been around model integrations, agent execution, and making long-running AI workflows more reliable. Outside of work, I build open-source tools for developers.

[Portfolio](https://yichenwu.dev) · [Resume](https://yichenwu.dev/resume.pdf) · [LinkedIn](https://www.linkedin.com/in/yichen-wu-198951234/) · [Email](mailto:yichenwujob@gmail.com)

## Selected Projects

- **Argus** helps coding agents test web apps like a QA engineer. They follow real user workflows and try edge cases, while Argus independently verifies suspected bugs before they’re reported. [Demo](https://yichenwu.dev/projects/argus) · [Engineering](https://github.com/chriswu727/argus#engineering) · [Source](https://github.com/chriswu727/argus)
- **AgentDetox** helps protect coding agents from persistent prompt injection and memory poisoning. It flags suspicious changes to agent memory, instructions, and skills so developers can review and undo them. [Demo](https://yichenwu.dev/projects/agentdetox) · [Evaluation](https://github.com/chriswu727/agentdetox#evidence-and-limits) · [Source](https://github.com/chriswu727/agentdetox)
- **memBrain** is an experimental long-term memory engine for AI agents, inspired by how humans form memories, recall past experiences, and update their understanding over time. *In development.* [Source](https://github.com/chriswu727/memBrain)
- **Myth Atlas** is an interactive exploration of striking parallels between myths from different cultures, from great floods to the destruction and rebirth of the world. [Live site](https://myth-atlas.vercel.app/en) · [Source](https://github.com/chriswu727/myth-atlas)

## Professional Experience

### DaoAI Robotics

I work on a generative filmmaking platform used by thousands of people, with support for more than 10 model providers.

- **AI Platform:** I integrate language, image, video, and audio models through shared APIs. For our agents’ long-running generation jobs, I handle idempotent submission, progress tracking, and recovery from provider errors.
- **SuperAgent:** I led development of the filmmaking agent from the first web prototype through the desktop release. It plans shots, writes and runs Python scripts to edit footage, and remembers filmmakers’ preferences across projects.
- **Director:** I built the backend for a collaborative filmmaking copilot, including its agent loop and 40+ typed tools for a shared canvas. I used PostgreSQL and Redis Streams so filmmakers can resume conversations and catch up on missed updates after reconnecting.
- **Video Analytics:** I was responsible for workflow processing and per-camera state on a real-time traffic monitoring platform. I built 20+ reusable nodes and optimized tracking for a deployment handling up to 48 live camera streams.

### SageArk

I built the Python APIs that connected our career planning app to a teammate’s recommendation model. We piloted the app with university students. I also built the company website in Next.js and automated its deployment to AWS.

## Background & Tech Stack

MS Computer Engineering, Northwestern · BS Computer Engineering, UIUC · AWS Certified Solutions Architect – Associate

Python, TypeScript, FastAPI, PostgreSQL, Redis, Celery, React, Next.js, Docker, Kubernetes, AWS
