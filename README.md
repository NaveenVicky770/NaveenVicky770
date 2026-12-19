# Naveen Kumar Veerapalli

Senior Software Engineer at the Centre of Data for Public Good (CDPG), IISc Bangalore, and open-source maintainer with [DataKaveri](https://github.com/datakaveri). I build services that move large datasets into shared storage and provision GPU notebooks for researchers.

## [Files Connect API](https://github.com/datakaveri/files-connect-api) · Maintainer

I maintain the API and background workers that handle dataset uploads, downloads, ZIP archives and data-readiness reports across Amazon S3, MinIO and Google Cloud Storage.

- **Reliability.** I added [Redis Cluster support for MahaAgX](https://github.com/datakaveri/files-connect-api/commit/457157a812c30df8d503b21d14ce2067662dcb24) and [Redis Sentinel support](https://github.com/datakaveri/files-connect-api/pull/113) so the API and workers can recover when the primary Redis node changes.
- **Release maintenance.** I merged the [v2.4 stable branch into main](https://github.com/datakaveri/files-connect-api/commit/f3b3fdc9e12f5bc2f7c3019d77ab4451a546cfec) and published the [release documentation and AGPL license metadata](https://github.com/datakaveri/files-connect-api/commit/dd6b19fe8f1a23e761337c41838e4008bda9ff25).
- **Contributor support.** As of December 2026, I’ve merged 46 pull requests, including 12 from other contributors. Examples include a [duplicate-checking fix for data-readiness reports](https://github.com/datakaveri/files-connect-api/pull/82) and [TANUH integration work](https://github.com/datakaveri/files-connect-api/pull/102).

## [Sandbox Connect API](https://github.com/datakaveri/sandbox-connect-api) · Contributor

I work on Kubernetes and Kubeflow infrastructure for hosted notebooks. I [refactored the worker to use separate CPU and GPU templates](https://github.com/datakaveri/sandbox-connect-api/commit/996fd6c9c3d53917c9be228c13627e7e08ed1670) and [added a check that waits for the notebook’s platform token](https://github.com/datakaveri/sandbox-connect-api/commit/66517a636e5efdf3500b2e57decff59392d77cea) before proceeding with startup.

## Where the projects meet

The [Maharashtra Agriculture Data Exchange (MahaAgX)](https://mahaagx.maharashtra.gov.in/) offers agricultural data banks and a GPU sandbox. [DataKaveri’s public MCP client configuration](https://github.com/datakaveri/iudx-mcp-server/blob/46a6b29ae05f18bd0ffa166177fc1c05e322e2d7/docker-compose.yml#L17-L18) points to both APIs on the government portal. My work on the sandbox includes a [MahaAgX deployment guide](https://github.com/datakaveri/sandbox-connect-api/commit/1a417652efb50e456bfd6752ccb5f83b59f611eb) and a [production scheduling profile](https://github.com/datakaveri/sandbox-connect-api/commit/46f4cff559fa8bdf2b0000b09723d25c1c452d71).

### Contribution snapshot · December 2026

| Project | My non-merge commits on `main` | Pull requests I merged |
| --- | ---: | ---: |
| [Files Connect API](https://github.com/datakaveri/files-connect-api/commits/f3b3fdc9e12f5bc2f7c3019d77ab4451a546cfec/) | 96 of 219 | 46 |
| [Sandbox Connect API](https://github.com/datakaveri/sandbox-connect-api/commits/9253d22ac272b12ed055aa8e54dfe9db9ae2724b/) | 99 of 193 | 12 |

Commit counts include work recorded under my full name and GitHub username. Pull request counts cover all branches.

## Contact

[Portfolio](https://naveenvicky.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/naveenvicky/)

- 📱 **Phone**: +91 9505444749 (WhatsApp available)
- 📧 **Email**: [naveenvicky770@gmail.com](mailto:naveenvicky770@gmail.com)
