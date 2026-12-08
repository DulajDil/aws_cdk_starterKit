# AWS CDK Starter Kit

A blank TypeScript CDK project I use as the starting point for new stacks. It has no resources yet. Add yours in `lib/aws_cdk_starter_kit-stack.ts`.

**Built with:** AWS CDK v2 · TypeScript · Jest

---

## Use it

You need Node.js 20+ and the AWS CLI with a profile.

```bash
npm install
npx cdk bootstrap   # first time only, per account and region
```

Then one command cleans, builds, tests, synthesises and deploys:

```bash
npm run cdk
```

## Commands

| Command | What it does |
| - | - |
| `npm run build` | Compile TypeScript |
| `npm test` | Run the Jest tests |
| `npx cdk diff` | Show what a deploy would change |
| `npx cdk synth` | Print the CloudFormation template |
| `npm run cdk` | Clean, build, test, synth and deploy in one go |
| `npm run destroy` | Remove the stack |

## Project layout

```
bin/    CDK app entry point
lib/    your stack goes here
test/   Jest tests
```
