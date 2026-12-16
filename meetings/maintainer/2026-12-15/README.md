# Dragonfly Community Meeting 2026-12-15

## Attendees

- [Gaius](https://github.com/gaius-qi) (ByteDance/Dragonfly)
- [mingcheng](https://github.com/mingcheng) (Ant Group/Nydus)
- [Zhou Xu](https://github.com/fcgxz2003) (Dalian University of Technology/Dragonfly)
- [Zuliang Wang](https://github.com/CooooolFrog) (Alibaba Cloud/Dragonfly)
- [Yuan Yang](https://github.com/yyzai384) (Alibaba Cloud/Dragonfly)
- [Kaiyong Yang](https://github.com/BraveY) (Ant Group/Nydus)
- Ying Lv
- [Muyu Yang](https://github.com/LunaWhispers) (Alibaba/Dragonfly)
- Jeffrey Li

## Topics

The agenda included follow-ups from the previous meeting and new topics. See [community#211](https://github.com/dragonflyoss/community/issues/211).

1. **CNCF AI Technical Community Group Presentation** — Review preparations for the [Dragonfly presentation](https://github.com/dragonflyoss/dragonfly/issues/5026). @BraveY
2. **Dragonfly TechDocs Assessment** — Follow up on the [documentation assessment](https://github.com/cncf/techdocs/issues/335) and kickoff call. @mingcheng
3. **KCD Hangzhou 2026** — Plan a blog post about the Dragonfly talk that [Gaius](https://github.com/gaius-qi) and [imeoer](https://github.com/imeoer) gave in the AI Infra track at [KCD Hangzhou](https://community2.cncf.io/events/details/cncf-kcd-hangzhou-presents-kcd-hangzhou-2026/) on November 28. @mingcheng
4. **KubeCon + CloudNativeCon Shanghai** — Prepare a talk proposal. @mingcheng
5. **Dragonfly Performance Benchmark** — Review Huawei’s benchmark code and [preliminary results](https://gitcode.com/lvying6/dragonfly-install/issues/42). @gaius-qi, @BraveY, and Ying Lv
6. **Nydus Chunk Group Caching** — Discuss how Nydus caches data at the chunk group level. @BraveY
7. **KubeCon + CloudNativeCon Europe** — Prepare a talk proposal. @chlins and @BraveY
8. **Huawei Protocol Compatibility** — Discuss what would be required to support Huawei’s protocols. @BraveY and Ying Lv

## Done

- [Kaiyong Yang](https://github.com/BraveY) confirmed that he will present Dragonfly to the CNCF AI Technical Community Group on January 5, 2027, at 14:00 Beijing time (UTC+8). See [dragonfly#5026](https://github.com/dragonflyoss/dragonfly/issues/5026).
- [Zuliang Wang](https://github.com/CooooolFrog) opened [dragonfly#5164](https://github.com/dragonflyoss/dragonfly/issues/5164) to continue the discussion about contributing and maintaining a Go client.

## Actions

- @mingcheng will coordinate with the CNCF TechDocs team to confirm a time for the kickoff call.
- @mingcheng will publish a recap of the KCD Hangzhou talk on the [Dragonfly blog](https://d7y.io/blog/).
- Review open issues across the four [project repositories](#project-issues).

## Project Issues

- Client: <https://github.com/dragonflyoss/client/issues>
- Dragonfly: <https://github.com/dragonflyoss/dragonfly/issues>
- Helm Charts: <https://github.com/dragonflyoss/helm-charts/issues>
- Nydus: <https://github.com/dragonflyoss/nydus/issues>

## Discussion

- **Dragonfly TechDocs Assessment** — The assessment covers the accuracy, organization, and readability of the Dragonfly documentation. The CNCF TechDocs team has opened a [draft analysis](https://github.com/cncf/techdocs/pull/458).
- **KCD Hangzhou Recap** — @gaius-qi and @mingcheng discussed sharing highlights from the talk on the Dragonfly website.
- **Nydus v3** — [Gaius](https://github.com/gaius-qi) introduced the new features in Nydus v3.
- **Project Issue Review** — Participants reviewed issues opened in Dragonfly and Nydus over the past two weeks.
  - [dragonfly#5180](https://github.com/dragonflyoss/dragonfly/issues/5180) — Add an option for structured JSON logs in the scheduler’s console output.
  - [dragonfly#5178](https://github.com/dragonflyoss/dragonfly/issues/5178) — After a seed peer fails to download from the origin, the scheduler can direct the next peer to the origin even when healthy peers are available.
  - [dragonfly#5168](https://github.com/dragonflyoss/dragonfly/issues/5168) — Dragonfly can serve cached content from a private registry without checking the requester’s credentials.
  - [dragonfly#5167](https://github.com/dragonflyoss/dragonfly/issues/5167) — The Helm chart writes some client settings to configuration paths that `dfdaemon` does not read.
  - [dragonfly#5166](https://github.com/dragonflyoss/dragonfly/issues/5166) — The scheduler logs the registry’s `Authorization` header in plain text at the `INFO` level.
  - [dragonfly#5164](https://github.com/dragonflyoss/dragonfly/issues/5164) — Alibaba Cloud proposed contributing and maintaining a Go implementation of the Dragonfly client.
  - [nydus#2300](https://github.com/dragonflyoss/nydus/issues/2300) — Add support for EROFS inode page cache sharing (`inode_share`) to the `fanotify` and `fileio` kernel-mode read paths in Nydus v3.

## Next Meeting

- Date: 2026-12-29
- Host: [Gaius](https://github.com/gaius-qi)
