# Royale OS
### An intelligent operating system for independent creative businesses

A fashion founder may explain a collection to a designer, an editor and a production partner three different times. Each handoff can lose a reference, a constraint or an approval. Royale OS is being built to carry those decisions with the work. The founder sets the direction and retains final creative authority.

[Explore the project](index.html) · [Watch the 50-second evidence walkthrough](media/approval-study.mp4)

## Inside the ecosystem

| Part of the system | What it contributes |
| --- | --- |
| Specialist AI workforce | Role-specific assistance across design, editorial, research and operations. Specialists already support development through a separate team environment. In-product delegation with scoped access is a development goal. |
| Creative Studio | The Cutting Table brings the brief, references, editable work and review together. The local pilot demonstrates project revisions and approval-bound export. |
| House Intelligence | A shared knowledge layer is designed to connect approved identity, voice and cited research to creative decisions. The full living brand book and private Founder’s Notes are specified. |
| Business operations | Production records, deliverables and approvals provide a starting point. The wider vision connects campaign planning, sourcing and commercial operations to the same creative intent. |

## How the pilot works

A Next.js and TypeScript interface reads project records from local SQLite storage. Editable sources and revision history retain the working design. Approval identifies a specific source version. Local rendering can retrieve that approved version even after another edit. This separation gives the founder room to experiment without changing a signed-off deliverable. Model assistance is designed to sit alongside this workflow. The demonstrated export needs no model call.

## Evidence from the pilot

![Studio navigation and project reopening](media/studio.png)

The Studio brings Founder, Designer and Agency views into the same workspace.

![Production asset with an editable SVG download](media/source.png)

A production asset retains a route back to its editable source.

![Working caption B and revision controls](media/revision.png)

The pilot shows the newer working caption. The film pairs this captured state with the title from the approved PNG downloaded in the same dummy project. The film is an edited walkthrough of recorded evidence.

## Development status

- **Verified in the local pilot.** Reopen a project, save and restore a caption, protect it, and retrieve an approved historical export while retaining the newer working version.
- **In development.** Carry editable elements and protected decisions between creative workspaces. Extend the shared project record into specialist review and permission-aware handoffs.
- **Future capabilities.** The full living House, connected cultural research, private voice capture, in-product specialist delegation and a broader garment-to-business workflow.

## Building with Grok

Royale used Grok Build to explore the architecture of Royale OS. The documented contribution is an architecture conversation. With Ultra access, the founder would compare proposed revisions on the same dummy brief and assess whether Grok follows House guidance, preserves locked elements and explains changes clearly enough for a specialist to continue the work. Early feature access would allow those workflows to be evaluated as the product develops.

This repository is a media showcase. The application and its operating data are private.
