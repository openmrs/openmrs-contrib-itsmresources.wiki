#### *OpenMRS Infrastructure and ITSM docs*

- Infrastructure Providers
  - [AWS](Provider-AWS)
  - [Digital Ocean](Provider-DO)
  - [Jetstream](Provider-Jetstream)
  - [OSUOSL](Provider-OSUOSL)
  - [XSEDE](Provider-XSEDE)
- Internal/on premises Services
  - [Wiki/Confluence](Service-Confluence)
  - [Issues/JIRA](Service-JIRA)
  - [CI/Bamboo](Service-Bamboo)
  - [Metadata Builder environment/mdsbuilder](Service-mdsbuilder)
  - [Code quality/Sonar](Service-Sonar)
  - [Maven repository/Nexus](Service-Nexus)
  - [Talk/Discourse](Service-Discourse)
  - [Atlas](Service-Atlas)
  - [Modulus](Service-Modulus)
  - [ID Dashboard](Service-ID-dashboard)
  - [Static assets and redirects]()
  - [SVN]
  - [Links Shortener]
- Openmrs servers
  - [Demo]
  - [Dev, QA, UAT]
- External/Cloud Services
  - [DNS]()
  - [SMTP/Email provider]
  - [Helpdesk](Cloud-Services-Helpdesk)
  - [Git hosting](Cloud-Services-Git-hosting)
  - [CI/Travis]
  - [OpenMRS Website]
  - [Status page]
  - [Monitoring]
  - [Chat/IRC-Telegram]
- Software Licenses
  - [IntelliJ (JetBrains)](Licenses-IntelliJ\(JetBrains\))
- [Backups strategy](Backups-Strategy)
- [Guidelines for new servers](Guidelines-for-new-servers)


##### How to maintain this documentation
  - Use git clone/push to add or rename pages; online editor
  move all pages to root folder.
  - If you rename or add pages, make sure to
  update the `Home` to point to the new link.
  - Name pages as `type/type-subtype.md`, e.g. `Provider/Provider-AWS.md`
  so the search on the side is useful.
  - Use relative links
  - Do not add any credentials or sensitive data to this wiki
