# Smart Faculty — Badr University in Cairo

**School of Business & Economics**

Smart Faculty brings together a bilingual school website, a public virtual assistant, a quality assurance portal, and a smart attendance system. Visitors can explore the school and its academic programs, while staff can manage course documentation and review lecture attendance online.

[Visit the school website](https://buc-school-of-business-economics.vercel.app/) · [Get the 75-second demo video (MP4)](https://github.com/Mohamedtarek00212/smart-faculty-showcase/releases/download/showcase-v1/smart-faculty-demo.mp4)

## Project Overview

Students and visitors need clear information about what the school offers and what they will study. Inside the school, faculty and staff need accessible records for course preparation, quality assurance, and attendance. Smart Faculty addresses both needs through a public website and dedicated staff tools.

## Project Components

- **School Website** gives prospective and current students a place to browse academic programs, see study plans by level, and check upcoming events in Arabic or English.
- **Mr. Porter** answers common questions about the school and its programs. Visitors can ask a question from the website and follow relevant links for more detail.
- **Quality Assurance Portal** gives faculty members, teaching assistants, and quality assurance staff a shared workspace for organizing course files. Faculty can complete a course specification, save a draft, and return to it when the file needs updating.
- **Smart Attendance** gives instructors a lecture-level view of present, late, and absent records. Instructors can filter the roster by status and export an Excel report for review.

## Architecture

```mermaid
flowchart TD
    Visitors["Prospective students and visitors"] --> Site["School Website"]
    Site -->|"Website assistant"| Porter["Mr. Porter"]
    AcademicTeam["Faculty, teaching assistants and quality staff"] --> Quality["Quality Assurance Portal"]
    Instructors["Instructors"] --> Attendance["Smart Attendance"]
```

The school website and staff portal use **React** and **Vite**, with a **NestJS** backend and **PostgreSQL** accessed through **Prisma**. Mr. Porter is available from the public website. Smart Attendance runs as a separate application with a **React** dashboard and a **FastAPI** service.

## Screenshots & Demo

[![School website homepage with graduates tossing their caps and the announcements bar above](assets/demo-preview.webp)](https://github.com/Mohamedtarek00212/smart-faculty-showcase/releases/download/showcase-v1/smart-faculty-demo.mp4)

The demo follows a visitor through the school website and Mr. Porter, then shows a course specification being saved and an attendance report being exported. The portal and attendance scenes use demo workspaces.

### School Website

![Business Information Systems program page on the school website](assets/school-website.webp)

The BIS program page introduces the specialization and leads to its study plan.

### Mr. Porter

<img src="assets/mr-porter.webp" alt="Mr. Porter answering a visitor's question about what students study in BIS" width="420">

A visitor asks what students study in BIS and gets examples of subjects covered in the program.

### Quality Assurance Portal

![Course specification and saved draft confirmation in the demo workspace](assets/quality-assurance.webp)

A sample course specification is saved as a draft in the program workspace.

### Smart Attendance

![Demo lecture overview with counts for present, late, and absent students](assets/smart-attendance.webp)

The instructor view summarizes attendance for a sample lecture and provides access to the lecture report.

## Live Website

Explore the school's academic programs, study plans, events, and Mr. Porter. [School of Business & Economics website](https://buc-school-of-business-economics.vercel.app/)
