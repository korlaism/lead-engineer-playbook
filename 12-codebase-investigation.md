### Prompt 1

You are in a project that you are not familiar with.  
Read the root configuration files (`package.json`, `pyproject.toml`, `Makefile`, `docker-compose.yml`, `README` if it exists) and answer:

1. What does this system do? _(1 paragraph, in business language)_
2. What is the main tech stack?
3. How do you run it locally?
4. What are the main entry points?

Do **not** read the code yet. Only the configurations and the manifest.

### Prompt 2

Now explore the **folder structure** _(without opening files yet)_.  
List:

1. The **main modules** and what each one likely does
2. Where the **routes / controllers / handlers** are located
3. Where the **data layer / models** are located
4. Where the **tests** are located
5. What appears to be **critical code vs utility code**

If something is **not clear from the name**, note it as a **question/doubt**.

### Prompt 3

Choose a **core business flow** of this system  
_(e.g., user creation, payment processing, sending a notification)._

Trace the **complete path**:  
**entry → validation → logic → persistence → response**.

Indicate the **files involved at each stage**.

**Goal:** understand **how the layers communicate**, not the implementation details.

### Prompt 4

Based on what you mapped:

1. Which **files/modules are the most critical**? _(changes = high risk)_
2. Where are the **most isolated parts**? _(safe to modify)_
3. Is there **obvious duplicated code or inconsistent patterns**?
4. Is there **anything that seems fragile or poorly documented**?

**Do not suggest refactorings.**  
Only help me **understand the risk level of each area**.

### Prompt 5

I need to implement: **[task description]**

Based on the map you built:

1. Which **files should I read before starting**?
2. Which **files will I probably need to modify**?
3. Is there an **established pattern in the project for this type of change**?
4. What **tests exist that I can use as reference**?

**Do not implement yet.**  
Just **guide me.**

### Overview

- **High-level overview (configurations)** → “What is this system?”
- **Architecture map (structure)** → “How is it organized?”
- **End-to-end flow (one feature)** → “How do the pieces communicate?”
- **Risk map (where to modify)** → “What is fragile?”
- **Task guidance** → “Where should I start?”