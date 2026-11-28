# PrepPilot source-code access

The public [PrepPilot showcase](https://github.com/saikiranavvaru/PrepPilot) accepts source-access requests through its [issue form](https://github.com/saikiranavvaru/PrepPilot/issues/new?template=source-access.yml).

## Review process

1. The owner reviews each request manually.
2. The owner decides whether to approve, decline, or ask for clarification.
3. An issue submission never grants access automatically.
4. If declined, close the issue with a brief explanation. Do not post private applicant information.
5. If approved, grant only the least privilege supported by the repository's ownership model, then send the GitHub invitation.

Requests and issue comments are public. Applicants should not include secrets, private data, or sensitive contact information.

## Read-only access limitation

The source repository is currently a private repository owned by a personal GitHub account. GitHub's documented personal-repository collaborator model grants collaborators read and write access; it does not offer read-only collaborator access. Therefore, do not invite a requester to this personal private repository when the requirement is view/download without write access.

GitHub documents this limitation for [personal-account repositories](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/repository-access-and-collaboration/permission-levels-for-a-personal-account-repository) and documents a **Read** role for [organization repositories](https://docs.github.com/en/organizations/managing-user-access-to-your-organizations-repositories/managing-repository-roles/repository-roles-for-an-organization). The account currently has no organization. A future read-only sharing setup requires the owner to choose an organization, review transfer effects on open pull requests, deployment connections, secrets, and repository settings, and approve any repository transfer before it happens. No organization was created and no source access has been granted.

## Owner approval steps

Until the source repository is hosted in an approved organization with a Read role available:

- Review and respond to access requests only; do not invite applicants to the personal private source repository.
- If read-only sharing is approved later, move the source repository only after reviewing GitHub's transfer behavior and rechecking Cloudflare Pages deployment linkage.
- In the organization repository's **Settings → Collaborators and teams**, add the approved GitHub account with the **Read** role.
- Verify the granted role in the access list. Never grant Write or Admin when read-only access is intended.
