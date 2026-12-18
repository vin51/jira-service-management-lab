# Knowledge Base Portals in Jira Service Management

Two self-service portals that answer questions before anyone raises a ticket:

- **Staff help portal**: a service project with a knowledge base, categories, and request types organised into 8 groups (Customer Concerns, Systems Related Requests, Applications/Software, Hardware Maintenance, IT Security, General IT Support, Network Access, IT Purchase Request) for when an article does not help.
- **Vendor portal**: a separate, knowledge-only service project. Vendors can read articles but cannot raise requests.

Articles are Confluence pages in a linked space, shown on the portal through the JSM knowledge base feature.

## Design

| Audience | Portal (JSM project) | Articles live in |
| --- | --- | --- |
| Staff | Staff help portal | Staff knowledge space |
| Vendors | Vendor portal (knowledge only) | Vendor knowledge space |

Rules the design follows:

1. **One project, one audience.** Vendors are never customers of the staff project, and vendor knowledge is never linked to a staff project.
2. **Zero extra cost.** Portal customers are free. Agents and Confluence users are paid, so vendors are added only as portal customers, never as Jira or Confluence users.
3. **Spaces are still needed.** The JSM knowledge base is built on Confluence pages, so each audience gets its own space.

## What I found while testing

These behaviours were observed on my test site and shaped the design.

| Setting | What happened | Decision |
| --- | --- | --- |
| Link source type **Page** | "Who can view" and "Who can edit" were greyed out | Always link as **Space** |
| Who can view = **Only Confluence users** | A portal customer without Confluence saw nothing, and a staff user without the right group got "This space is locked, request access" | Not used on its own: it forces a paid Confluence seat per reader |
| Who can view = **All logged-in users** | Articles showed on the portal for customers with no Confluence account, but a Confluence user outside the editor groups could open the page by link | Chosen to avoid seat costs, with a content rule: only general, non-sensitive help goes in a linked space |
| Portal groups vs knowledge categories | They are separate: portal groups organise request types, categories organise articles | Mirror the names so the portal feels consistent |
| Platform limits | 30 categories per knowledge base, 100 articles per category, articles must be published | Plan the category structure up front |
| Free plan | The Confluence JSM access setting was read-only | Used a trial to complete the setup |
| External customers disabled | Adding an outside email failed with "External account type disabled in customer access settings" | Allow External under Jira apps > Customer Service Management > Customer access (organization admin may need to allow it) |

### Trade-off

| Option | Access | Cost |
| --- | --- | --- |
| 1. All logged-in users | Works for readers without Confluence. Sensitive content must stay out of the space. | No extra seats |
| 2. Only Confluence users | Tighter control over who can open pages | Every reader needs a paid Confluence seat |

I used Option 1 and documented the upgrade path to Option 2.

## Guides

The full implementation guide (where to click, step by step) and the testing checklist are kept in a private repository and are available on request through my GitHub profile.

- [Sample articles](./sample-articles): placeholder articles used for testing

## Screenshots

Taken on my personal Atlassian site. Browser toolbars, account names and avatars are removed or blurred.

### Staff portal
![Staff help center home with portal groups and knowledge base categories](./screenshots/01-staff-portal-home.png)
The staff portal groups request types under headings (General IT Support, Customer Support, HW & SW Support, Network Access, CyberSecurity Guides and Controls, System Issues). The knowledge base sits below with categories (Security, Operating Systems) and articles such as the 2FA guide.

![General IT Support request form](./screenshots/05-general-it-support-request-form.png)
Opening a group and choosing a request type shows the form to raise a request when an article does not help.

![Staff service queue](./screenshots/06-staff-service-queue.png)
The agent side: requests raised from the staff portal arrive in the project queue.

### Vendor portal
![Vendor portal knowledge base](./screenshots/02-vendor-portal-knowledge-base.png)
The vendor portal is knowledge only: categories and articles, no "Raise a request" section.

### Access tests
![Vendor opening the staff portal](./screenshots/03-vendor-cannot-open-staff-portal.png)
A vendor customer who opens the staff portal address gets an empty page. The navigation shows only Home, Vendor Project and Requests.

![Account without access opening the staff portal](./screenshots/04-account-without-access-sees-empty-staff-portal.png)
A second account without access to the staff project sees the same empty page.

### Confluence
![Confluence space with folders and articles](./screenshots/07-confluence-folders-and-spaces.png)
Articles are written in a Confluence space, organised in folders (for example "Security and Sign in") for authors. Portal categories are set separately in the Jira project.
