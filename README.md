# devsecops-monorepo-pipeline

what this is

one repo that shows a real devsecops pipeline
for a java multi-service monorepo

pipeline first, app later

high level

- jenkins declarative pipeline as main ci/cd
- github actions shadow pipeline
- multi-service build matrix (java 17)
- sbom generation (cyclonedx)
- dependency and image cve gating
- sonar + fortify sast hooks
- black duck oss / license policy gate
- docker image build + cosign signing
- helm + kubernetes deploy
- ephemeral preview env per branch
- blue/green rollout for prod + rollback
- otel / prometheus friendly

stack

- jenkins
- github actions
- docker / buildx
- helm / k8s
- sonar / fortify / black duck
- trivy / grype style scans
- cosign
- opa / gatekeeper ready at cluster side
