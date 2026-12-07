# Smart Faculty — Badr University in Cairo

**School of Business & Economics**

Smart Faculty helps students explore the school and its programs, and gives staff tools to manage course files and review lecture attendance.

![School homepage showing graduates tossing their caps beneath the yellow announcements bar](assets/demo-preview.webp)

**[Visit the Website](https://buc-school-of-business-economics.vercel.app/)** · **[Download Demo · 75s](https://github.com/Mohamedtarek00212/smart-faculty-showcase/releases/download/showcase-v1/smart-faculty-demo.mp4)**

**Explore the Demo** — The live website includes Mr. Porter. The video also shows the Quality Assurance Portal and Smart Attendance with demo data.

## Smart Faculty at a Glance

<picture>
  <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/Mohamedtarek00212/smart-faculty-showcase/main/assets/at-a-glance-mobile.webp">
  <img src="assets/at-a-glance.webp" alt="Four Smart Faculty interfaces. School Website to explore study plans, Mr. Porter for academic questions, Quality Assurance Portal to organize course files, and Smart Attendance to review lecture attendance.">
</picture>

[School Website](#school-website) · [Mr. Porter](#mr-porter) · [Quality Assurance Portal](#quality-assurance-portal) · [Smart Attendance](#smart-attendance)

## Why Smart Faculty

Prospective students need to know what they will study before choosing a program. Faculty and staff need to find, update, and review course records during the semester. The bilingual website and Mr. Porter make information easier to explore. The internal tools give staff a place to continue work on a course file or check attendance for a specific lecture.

## Project Components

### School Website

Choose a level in the Business Information Systems study plan to see the course titles and codes for each semester.

![The BIS study plan with Level 2 expanded to show fall and spring courses](assets/bis-study-plan.webp)

### Mr. Porter

Ask “What do students study in BIS?” to get examples of subjects in the program directly from the website.

<img src="assets/mr-porter.webp" alt="Mr. Porter answering what students study in BIS with examples of courses" width="408">

### Quality Assurance Portal

Complete a course specification, save it as a draft, and return to finish it in the program workspace.

![A sample course specification in the demo workspace with the Draft saved confirmation](assets/quality-assurance.webp)

### Smart Attendance

Select a lecture to see present, late, and absent records, then export its attendance report to Excel for review.

![Demo lecture dashboard showing present, late, and absent totals and the Download lecture Excel control](assets/smart-attendance.webp)

## Architecture

```mermaid
flowchart LR
    subgraph Faculty["School website and staff portal"]
        direction TB
        Website["React website"] --> Porter["Mr. Porter"]
        Portal["React quality assurance portal"] --> FacultyAPI["NestJS API"]
        FacultyAPI -->|Prisma| FacultyDB[("PostgreSQL")]
        FacultyAPI --> Attachments["Private attachment storage"]
    end

    subgraph Attendance["Smart Attendance"]
        direction TB
        Dashboard["React instructor dashboard"] --> AttendanceAPI["FastAPI service"]
        AttendanceAPI --> AttendanceDB[("Attendance records")]
    end
```

- **Website and portal** use React and Vite. The NestJS API manages course records in PostgreSQL through Prisma and uses private storage for attachments.
- **Smart Attendance** runs separately with a React and Vite dashboard and a FastAPI service. Local development uses SQLite, while the Docker setup uses PostgreSQL.
