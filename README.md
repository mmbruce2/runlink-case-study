# RunLink

Pickup games, organized.

RunLink is a deployed web application for finding pickup-sports runs, managing rosters, coordinating organizers, and moving a game from discovery through results. It replaces scattered group-chat coordination with explicit roles, capacity rules, waitlists, invitations, team drafts, and operational reporting.

- Live application: [runlinksocial.com](https://runlinksocial.com)
- Primary developer and repository owner: Max Bruce
- Origin: four-person University of Arkansas academic team project
- Current review status: public homepage available; authenticated testing is not invited yet

![RunLink public homepage](assets/runlink-homepage.png)

## Ownership and attribution

RunLink began as a four-person academic team project. The team contributed to the problem definition, product vision, backlog, Scrum process, and presentation. Max Bruce was one of the project's two documented developers, owns and administers the source repository, and built most of the current implementation as the primary developer.

At the audited source state, all 26 recorded commits were attributed to Max's GitHub account or email. This supports describing Max as the primary developer. It does not support a claim of sole conceptual authorship or erase the team's academic contribution.

## Product scope

### Players

- Browse and filter public runs by sport, location, date, title, or organizer
- View capacity, roster, organizer, venue, and run status
- Join, leave, or move onto a waitlist as capacity changes
- Join private runs through invitation links
- View upcoming runs, completed games, ratings, friends, notifications, and leaderboard standings

### Organizers

- Create and manage public or private runs
- Set venues, times, sports, capacity, and visibility
- Manage rosters and invitation links
- Start captain drafts and record game results
- Export run and organizer data as CSV

### Administrators

- Manage courts and user records
- Review operational and court-utilization information
- Access administrative reporting and exports

## Architecture

```mermaid
flowchart TB
    subgraph Users["Application roles"]
        Player["Player"]
        Organizer["Organizer"]
        Admin["Administrator"]
    end

    subgraph Vercel["Vercel deployment"]
        Web["Next.js App Router"]
        Web --> API["Server routes and API handlers"]
        API --> Reports["Reports and CSV exports"]
    end

    subgraph Supabase["Supabase"]
        Auth["Email and password authentication"]
        RLS["Row-Level Security policies"]
        DB[("Postgres data model")]
        Realtime["Realtime roster state"]
        RLS --> DB
        DB --> Realtime
    end

    Player --> Web
    Organizer --> Web
    Admin --> Web
    API --> Auth
    API --> RLS
    Realtime --> Web
```

The data model centers on scheduled runs and connects profiles, courts, RSVPs, teams, draft state, game results, ratings, friendships, and notifications. Row-Level Security separates public discovery, participant actions, organizer controls, and administrative access.

## Technology

- Next.js 16 App Router and React 19
- TypeScript
- Tailwind CSS
- Supabase Auth, Postgres, Realtime, and Row-Level Security
- Vercel deployment
- Zod and React Hook Form for validation and form handling

## Implementation highlights

- Designed role-aware workflows across player, organizer, and administrator surfaces
- Implemented run lifecycle states from open registration through waitlist, draft, active play, and completion
- Added capacity-aware RSVP behavior and private invitation flows
- Built captain drafting, result recording, ratings, friendship, notification, and leaderboard features
- Added administrative court management, utilization reporting, and CSV exports
- Consolidated the database into canonical migrations with documented access controls
- Added repeatable demo-seeding utilities, a smoke-test script, and a manual QA checklist

## Verification snapshot

The repository and deployed-source checks below were completed against audited commit `0d5a9e6`. Local build checks were rerun against the private working tree while public-readiness revisions were still pending:

- GitHub repository history: 26 recorded commits, all attributed to Max's account or email
- Vercel: successful Production deployment status for the audited commit
- Live destination: `https://runlinksocial.com` returned HTTP 200 and the expected RunLink product surface on July 31, 2026
- Local lint: `npm run lint` passed on July 31, 2026
- Local production build: `npm run build` passed on July 31, 2026, including TypeScript validation and generation of all 28 reported static pages
- Dependency audit: `npm audit` returned zero known vulnerabilities after the pending dependency refresh

The local checks confirm that the pending private working tree compiles cleanly. They do not claim that those pending revisions have been committed or deployed.

The repository also contains a manual QA checklist covering authentication, run discovery and creation, RSVP and waitlist behavior, private invitations, drafting, results and ratings, social features, administrative controls, and exports. That checklist documents the intended verification surface; it is not represented here as a fully executed test report.

## Security and reviewer access

The public homepage may be viewed as a product demonstration. Please do not attempt to sign in, create an account, test authenticated workflows, or probe application endpoints at this time.

The existing reusable demo-authentication path must be removed or rotated and a clean production deployment must be verified before login testing is invited. No credentials, private source files, database values, or course-submission materials are included in this case study.

## Honest limits

- RunLink is project evidence, not professional software-engineering tenure.
- It originated in an academic team setting; Max was the primary recorded implementation developer, not the project's sole contributor.
- A live deployment does not establish customers, active users, adoption, revenue, production scale, uptime commitments, or business outcomes. None are claimed.
- The current verification proves a successful build, deployment, accessible homepage, implemented routes, and documented controls. It does not claim that every authenticated workflow was re-tested during this review.
- Mobile refinement, maps, safety tooling, accessibility review, monitoring, and production-grade operational hardening remain reasonable future work.

## What this project demonstrates

RunLink is most useful as evidence of business-systems thinking: translating an ambiguous coordination problem into actors, permissions, data states, workflows, testable behavior, reports, and a deployed interface. It also shows practical implementation across product scoping, relational data design, access control, QA documentation, and operational handoff.

## License

This case study is published for portfolio review under an all-rights-reserved
notice. It does not publish or grant reuse rights to the private RunLink source.
