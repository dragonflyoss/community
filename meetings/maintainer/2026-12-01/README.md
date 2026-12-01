# Dragonfly Community Meeting 2026-12-01

## Attendees

- [Gaius](https://github.com/gaius-qi) (ByteDance/Dragonfly)
- [mingcheng](https://github.com/mingcheng) (Ant Group/Nydus)
- [Zhou Xu](https://github.com/fcgxz2003) (Dalian University of Technology/Dragonfly)
- [Zuliang Wang](https://github.com/CooooolFrog) (Alibaba Cloud/Dragonfly)
- [Lei Huang](https://github.com/darsyhuang) (Ant Group/Nydus)
- [Yuan Yang](https://github.com/yyzai384) (Alibaba Cloud/Dragonfly)
- [Changfu Zhang](https://github.com/Zephyrcf) (University of Science and Technology Beijing/Nydus)
- [Yifan Cao](https://github.com/EvanCley) (Alibaba Cloud/Dragonfly)
- [Kaiyong Yang](https://github.com/BraveY) (Ant Group/Nydus)

## Topics

The following topics were carried forward from the previous meeting.

1. **CNCF AI Technical Community Group Discussion/Presentation** — Confirm the date for the discussion/presentation. Refer to [dragonfly#5026](https://github.com/dragonflyoss/dragonfly/issues/5026).
2. **Dragonfly TechDocs Assessment** — Confirm the date for the kickoff meeting. Refer to [cncf/techdocs#335](https://github.com/cncf/techdocs/issues/335).
3. **KCD Hangzhou 2026** — The event was held on November 28. [gaius-qi](https://github.com/gaius-qi) and [imeoer](https://github.com/imeoer) presented the Dragonfly talk in the AI Infra track. Refer to [KCD Hangzhou 2026](https://community2.cncf.io/events/details/cncf-kcd-hangzhou-presents-kcd-hangzhou-2026/).
4. **Alibaba Cloud Dragonfly Client Upgrade** — Discuss the proposal to contribute and maintain a Go client. Refer to [community#208](https://github.com/dragonflyoss/community/issues/208).
5. **Nydus fanotify cold read behavior after daemon exit** — Refer to [nydus#2270](https://github.com/dragonflyoss/nydus/issues/2270).

## Done

## Actions

- Confirm the date for the Dragonfly TechDocs Assessment kickoff meeting.
- Share the KCD Hangzhou talk outcome on the Dragonfly website.
- Discuss the Alibaba Cloud Go client proposal and its maintenance plan.
- Review the issues of each project, refer to [Project Issues](#project-issues).

## Project Issues

- Client: <https://github.com/dragonflyoss/client/issues>
- Dragonfly: <https://github.com/dragonflyoss/dragonfly/issues>
- Helm Charts: <https://github.com/dragonflyoss/helm-charts/issues>
- Nydus: <https://github.com/dragonflyoss/nydus/issues>

## Discussion

- **CNCF AI Technical Community Group Presentation** — The session is scheduled for January 5, 2027, at 14:00 Beijing time (UTC+8).
- **Dragonfly TechDocs Assessment** — [mingcheng](https://github.com/mingcheng) will continue coordinating with the CNCF TechDocs team.
- **Dragonfly Website Blog** — Dragonfly talk at KCD Hangzhou 2026 ([d7y.io](https://d7y.io/)). [@gaius-qi](https://github.com/gaius-qi) [@mingcheng](https://github.com/mingcheng)
- **Go Client Follow-up Discussion** — Open a new issue for further discussion. [@CooooolFrog](https://github.com/CooooolFrog)

- **Project Issue Review** — Review new issues and progress in Dragonfly and Nydus over the past two weeks, including:
  - [dragonfly#5128: POST /api/v1/jobs with an invalid body returns two JSON documents in one response](https://github.com/dragonflyoss/dragonfly/issues/5128).
  - [dragonfly#5130: Manager and scheduler panic at startup when tracing.protocol is unsupported](https://github.com/dragonflyoss/dragonfly/issues/5130).
  - [dragonfly#5132: Creating or updating a cluster returns 200 with a null body when the transaction fails to commit](https://github.com/dragonflyoss/dragonfly/issues/5132).
  - [dragonfly#5134: Pagination links for an empty list point to invalid pages](https://github.com/dragonflyoss/dragonfly/issues/5134).
  - [dragonfly#5149: Stale active scheduler rows remain after a scheduler IP change](https://github.com/dragonflyoss/dragonfly/issues/5149).
  - [dragonfly#5151: Manager crash-loops on restart when DRAGONFLY_PAT is set](https://github.com/dragonflyoss/dragonfly/issues/5151).
  - [nydus#2232: Blob cache has no on-disk size bound](https://github.com/dragonflyoss/nydus/issues/2232).
  - [nydus#2265: Deduplicate chunk groups within a blob and across layers](https://github.com/dragonflyoss/nydus/issues/2265).
  - [nydus#2270: Fanotify cold reads can silently return zeros after daemon exit with an incomplete cache](https://github.com/dragonflyoss/nydus/issues/2270).

## Next Meeting

- Date: 2026-12-15
- Host: @CooooolFrog
