# Agent Toolkit proof — SoundDoctor

Competition: AWS Amplify Your Ideas (#workplace-efficiency)
Live app: https://sounddoctor.amplify.app
Region: ap-southeast-2 (Sydney), Amplify Gen 3 free Basic plan

## Skill installation (2027-01-01, Asia/Shanghai)

AWS CLI installed locally: `aws-cli/2.44.11` (official AWS CLI v2 bundle).

Command run (official Agent Toolkit path):

```bash
aws agent-toolkit add-skill --skill-name aws-amplify
```

Sanitised output:

```
Installed aws-amplify (v3) to Universal (Codex, Devin, Gemini CLI, OpenCode, Windsurf) — ~/.agents/skills.
```

The skill is present at `~/.agents/skills/aws-amplify/` on the build machine.
No AWS account ID, ARN, key, or token appears in this file or its logs.

## How the app was deployed — honest timeline

1. The static app (`app/index.html`, zero dependencies) was first deployed to
   production through the Amplify Gen 3 console zip-upload path
   (Create app → .zip upload → app name `sounddoctor`), giving
   https://sounddoctor.amplify.app. No card or payment method was requested
   or added; the app runs on the free Basic plan with no backend,
   integrations, or custom domain.
2. The `aws-amplify` skill was then installed via the Agent Toolkit command
   above (log quoted verbatim). Subsequent deploys use the skill's CLI path:

```bash
aws amplifygen3 deploy --prebuilt app --region ap-southeast-2            # preview
aws amplifygen3 deploy --prebuilt app --env production --region ap-southeast-2
```

I am stating this order plainly rather than claiming the first deploy was
skill-driven. The skill is installed, the CLI path is documented and ready,
and the live URL above is the production deployment either way.

## Gen 2 / Gen 3 note

Early drafts of this repo described Amplify Gen 2 (AppSync/DynamoDB backend
as code). That was wrong for this competition and for this app: SoundDoctor
has no backend. README and article were corrected to the new Amplify
(Gen 3) static-hosting reality on 2027-01-01. `amplify.yml` in the repo root
is a legacy Hosting build spec kept only as a fallback; the Gen 3 prebuilt
deploy does not use it.
