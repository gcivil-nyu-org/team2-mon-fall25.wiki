# High Level Context Diagram
<img width="812" height="939" alt="image" src="https://github.com/user-attachments/assets/c250334b-4546-4b0a-85b1-1453ad56a623" />


# User Personas
## Student/Team Member
Students and team members are individuals who participate in collaborative projects or coursework and need a platform to coordinate their work. They can register on the platform and join workspaces assigned to them by teachers or team leaders.
In a workspace, students can contribute to shared notes, allowing them to document ideas and meeting content in real-time. They can upload resources like documents and presentations, organize them with tags, and search for materials easily. They participate in discussions through message boards and chat by posting updates, asking questions, and reacting to messages.
Students create personal tasks to manage their workload and update task status to keep their team informed. They add availability slots to the calendar, propose meetings, and respond to event invitations to coordinate schedules. The platform's AI features help them summarize notes, generate brainstorming ideas, and create study plans. They can also view personal analytics to track their contributions and engagement.

## Teacher/Team Lead
Teachers and team leaders are instructors or project managers who oversee collaborative workspaces and guide their students or team members. They can create workspaces for classes or projects, configure settings, and invite members to join.
Teachers upload lecture notes, assignments, and course materials that students need. They organize content using folders, tags, and pinned documents for easy navigation. They post announcements to the message board and moderate discussions to maintain constructive communication.
Teachers create and assign tasks to students, define task dependencies, and monitor progress through the Kanban board. They provide feedback on tasks and use the calendar to create events with RSVP tracking, view team availability, and set up office hours. AI tools help them generate content summaries, create study plans, and produce brainstorming prompts. They access team analytics to monitor engagement and performance, and they can add or remove workspace members, rename workspaces, and delete completed projects.

## Administrator
The administrator oversees the entire CollabDesk platform to ensure security, compliance, and a safe environment for all users. They have full access across all workspaces to provide support and enforce policies. Basically, we as the developers are the admins, we wanted full moderation and access since we didn't want to create a black box.
Administrators create and manage users, groups, and workspaces system-wide. They configure roles and permissions and delete inactive accounts or those violating policies. They continuously monitor content across the platform and remove inappropriate or harmful material. When users report problematic content, administrators review reports and take action, including deleting content or restricting user access.
Administrators post system-wide announcements about maintenance or policy updates and can pin important posts for visibility. They manage system-wide tags to keep content organized and searchable. They configure global AI settings and monitor AI usage to ensure appropriate use.
Administrators access audit logs to track activities and investigate issues, maintaining accountability. They view system-wide analytics on adoption, engagement, and performance at all levels. When technical issues arise, they provide support and resolve platform concerns, ensuring CollabDesk remains reliable and secure.

# Epics
## Join and View Workspace - Student/Team Member
Students and team members can join workspaces they are invited to or assigned to. They can view workspace details, browse available resources, and navigate through different sections of their workspace to stay informed about team activities and project updates.
- As a student/team member, I want to view workspaces I am assigned to so that I can see which teams or classes I belong to.
- As a student/team member, I want to join a workspace by invitation or request so that I can start collaborating with my team.
- As a student/team member, I want to navigate through different workspace sections (notes, resources, tasks, calendar) so that I can access all project materials efficiently.
- As a student/team member, I want to view workspace members and their roles so that I know who I am collaborating with.

## Collaborate on Notes - Student/Team Member & Teacher/Team Lead
Users can create, edit, and collaborate on notes in real-time within their workspace. Notes can be personal or shared with the team, allowing for seamless documentation of ideas, meeting minutes, lecture content, and project planning. Users can organize notes with tags and folders for easy retrieval.
- As a student/team member, I want to create personal notes so that I can document my own ideas and learning.
- As a student/team member, I want to co-edit shared notes in real-time with my team so that we can collaborate seamlessly during meetings.
- As a student/team member, I want to view all shared notes within my workspace so that I can access team documentation.
- As a teacher/team lead, I want to create and share lecture notes or meeting minutes so that my students/team members have access to important content.
- As a teacher/team lead, I want to organize notes into folders and categories so that content is structured and easy to find.
- As a student/team member, I want to search for notes by keyword or tag so that I can quickly find relevant information.

## Share Resources - Student/Team Member & Teacher/Team Lead
Users can upload, organize, and share various types of resources including documents, files, links, presentations, and other materials. Resources can be tagged, filtered, and pinned for quick access. This centralizes all project materials in one location for the entire team.
- As a student/team member, I want to upload my own documents and files so that I can share my contributions with the team.
- As a student/team member, I want to view shared resources within my workspace so that I can access all project materials.
- As a student/team member, I want to tag my uploaded files so that I can categorize and organize them effectively.
- As a student/team member, I want to search and filter resources by tag, name, or owner so that I can find specific materials quickly.
- As a teacher/team lead, I want to upload lecture materials, assignments, and syllabi so that my class/team can access course content.
- As a teacher/team lead, I want to pin important documents so that they are highly visible to all members.
- As a teacher/team lead, I want to update or delete outdated materials so that the workspace remains clean and current.

## Chat & Message - Student/Team Member & Teacher/Team Lead
Users can communicate through real-time chat and message boards within their workspace. Message boards support threaded discussions, reactions, and replies, creating an organized communication channel for announcements, questions, and general team conversation.
- As a student/team member, I want to post messages to my team's message board so that I can share updates and ask questions.
- As a student/team member, I want to read, search, and reply to messages within my workspace so that I can follow discussions.
- As a student/team member, I want to react to messages with emojis so that I can provide quick feedback.
- As a student/team member, I want to edit and delete my own messages so that I can correct mistakes.
- As a teacher/team lead, I want to read and moderate message threads so that communication stays constructive and on-topic.
- As a teacher/team lead, I want to delete inappropriate messages within my workspace so that the environment remains professional.
- As a teacher/team lead, I want to search all messages within my workspace so that I can find important information quickly.

## Manage Tasks - Student/Team Member & Teacher/Team Lead
Users can create, assign, and track tasks using a Kanban board interface. Tasks can have dependencies, priorities, and progress tracking. This feature helps teams coordinate work, meet deadlines, and maintain accountability for project deliverables.
- As a student/team member, I want to create personal tasks so that I can manage my own workload.
- As a student/team member, I want to view tasks assigned to me so that I know what I need to complete.
- As a student/team member, I want to update my task progress and status so that my team can see how I am performing.
- As a student/team member, I want to see task dependencies so that I understand how my work relates to others.
- As a teacher/team lead, I want to create tasks and assign them to students/team members so that objectives are met efficiently.
- As a teacher/team lead, I want to view all tasks for my team and monitor progress so that I can track project completion.
- As a teacher/team lead, I want to define task dependencies so that timelines are maintained and work flows logically.
- As a teacher/team lead, I want to provide feedback on tasks so that I can guide performance and ensure quality work.

## Schedule Meetings - Student/Team Member & Teacher/Team Lead
Users can manage availability slots, create events with RSVP tracking, and coordinate group meetings. The calendar feature allows teams to find common meeting times, schedule office hours, and organize project milestones with clear agendas and participant lists.
- As a student/team member, I want to add and update my availability slots so that my team knows when I am free.
- As a student/team member, I want to propose group events with RSVP so that I can schedule meetings with my peers.
- As a student/team member, I want to respond to RSVP for events so that others know if I can participate.
- As a student/team member, I want to view event agendas and resources so that I know how to prepare for meetings.
- As a teacher/team lead, I want to create office hour slots so that students can book time with me.
- As a teacher/team lead, I want to create class or team events with RSVP so that everyone is informed and can confirm attendance.
- As a teacher/team lead, I want to view team members' availability so that I can find optimal meeting times.
- As a teacher/team lead, I want to review RSVP summaries so that I can track overall participation and plan accordingly.

## Use AI Assistance - Student/Team Member & Teacher/Team Lead
Users can leverage AI features for summarizing notes, generating study plans, brainstorming ideas, and creating action items. AI assistance accelerates decision-making, helps with organization, and provides intelligent prompts to enhance productivity and learning.
- As a student/team member, I want to generate quick summaries from my notes so that I can review key points efficiently.
- As a student/team member, I want AI to suggest micro-tasks for self-study so that I can plan my learning effectively.
- As a student/team member, I want to generate brainstorming prompts for individual idea exploration so that I can think creatively.
- As a student/team member, I want to view and clear my AI-generated content so that my workspace remains organized.
- As a teacher/team lead, I want to generate summaries for lecture notes so that students have access to concise content.
- As a teacher/team lead, I want to create study plans for students and assign shared plans so that learning objectives are coordinated.
- As a teacher/team lead, I want to generate brainstorming prompts for group ideation sessions so that collaborative creativity is facilitated.
- As a teacher/team lead, I want to create custom AI summary templates for repeated use so that consistent summaries can be produced quickly.

## Post Announcements - Teacher/Team Lead
Teachers and team leads can create, pin, and manage announcements on the message board. Announcements are highlighted to ensure visibility and can be used to communicate important updates, deadlines, policy changes, or critical information to all workspace members.
- As a teacher/team lead, I want to post announcements to my workspace message board so that important information is shared with everyone.
- As a teacher/team lead, I want to pin announcements at the top of the feed so that critical messages remain visible.
- As a teacher/team lead, I want to edit my announcements so that I can correct errors or update information.
- As a teacher/team lead, I want to delete outdated announcements so that the message board stays current and relevant.

## Epic 9: Create and Manage Workspace - Teacher/Team Lead
Teachers and team leads can create new workspaces for classes or projects, configure workspace settings, invite and manage members, and maintain workspace organization. This includes renaming workspaces, adding or removing members, and archiving or deleting completed projects.
- As a teacher/team lead, I want to create a workspace for my class or team so that I can establish a collaborative environment.
- As a teacher/team lead, I want to invite members to my workspace so that the right people have access to collaborate.
- As a teacher/team lead, I want to share initial documents and resources when creating a workspace so that members have starting materials.
- As a teacher/team lead, I want to rename workspaces so that names remain relevant as projects evolve.
- As a teacher/team lead, I want to add or remove members from my workspace so that team composition reflects current needs.
- As a teacher/team lead, I want to configure workspace settings and permissions so that collaboration rules are clear.
- As a teacher/team lead, I want to delete workspaces that I manage when projects are complete so that only active ones remain.

## System Moderation & Governance - Admin
Administrators oversee the entire platform, ensuring compliance, security, and proper system functioning. They can create and manage users, groups, and workspaces across the system, moderate content, manage permissions, review audit logs, and enforce community policies to maintain a safe and productive environment.
- As an admin, I want to create and manage users, groups, and workspaces across the system so that organizational needs are supported.
- As an admin, I want to view all workspaces, messages, and content system-wide so that I can monitor platform health and compliance.
- As an admin, I want to update user roles and permissions so that access rights are properly managed.
- As an admin, I want to delete users, groups, or workspaces that violate policies or are no longer active so that the system remains secure.
- As an admin, I want to delete inappropriate posts, messages, or resources so that harmful content is removed.
- As an admin, I want to post and pin system-wide announcements so that all users are informed of important platform updates.
- As an admin, I want to view audit logs and analytics across all workspaces so that I can evaluate platform adoption and performance.
- As an admin, I want to configure global AI settings and templates so that AI usage is standardized across the platform.
- As an admin, I want to manage system-wide tags and organizational structures so that content remains consistent and searchable.
