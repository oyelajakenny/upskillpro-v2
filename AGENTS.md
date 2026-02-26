# AGENTS.md

## Cursor Cloud specific instructions

### Project Overview
UpSkillPro is an online learning platform with two services:
- **API** (`/api`) — Express.js backend on port 3001, using DynamoDB
- **Frontend** (`/frontend`) — Next.js 15 app on port 3000

### Prerequisites
- Node.js 20.x (required by `api/package.json` engines field)
- Docker (for DynamoDB Local)

### Running DynamoDB Local
The API requires DynamoDB. For local dev, run DynamoDB Local via Docker:
```
sudo dockerd &>/tmp/dockerd.log &
sudo docker start dynamodb-local || sudo docker run -d --name dynamodb-local -p 8000:8000 amazon/dynamodb-local
```
AWS SDK v3 (`^3.732.0`) picks up `AWS_ENDPOINT_URL=http://localhost:8000` from the API `.env` file automatically — no code changes needed.

If the DynamoDB table does not exist yet, create it with:
```
export PATH=$HOME/.local/bin:$PATH
AWS_ACCESS_KEY_ID=fakeAccessKeyId AWS_SECRET_ACCESS_KEY=fakeSecretAccessKey aws dynamodb create-table \
  --endpoint-url http://localhost:8000 --table-name LearningPlatform --billing-mode PAY_PER_REQUEST \
  --attribute-definitions AttributeName=PK,AttributeType=S AttributeName=SK,AttributeType=S \
    AttributeName=GSI1PK,AttributeType=S AttributeName=GSI1SK,AttributeType=S \
    AttributeName=GSI2PK,AttributeType=S AttributeName=GSI2SK,AttributeType=S \
    AttributeName=GSI3PK,AttributeType=S AttributeName=GSI3SK,AttributeType=S \
    AttributeName=GSI4PK,AttributeType=S AttributeName=GSI4SK,AttributeType=S \
    AttributeName=GSI5PK,AttributeType=S AttributeName=GSI5SK,AttributeType=S \
    AttributeName=GSI6PK,AttributeType=S AttributeName=GSI6SK,AttributeType=S \
    AttributeName=GSI8PK,AttributeType=S AttributeName=GSI8SK,AttributeType=S \
  --key-schema AttributeName=PK,KeyType=HASH AttributeName=SK,KeyType=RANGE \
  --global-secondary-indexes \
    '[{"IndexName":"GSI1","KeySchema":[{"AttributeName":"GSI1PK","KeyType":"HASH"},{"AttributeName":"GSI1SK","KeyType":"RANGE"}],"Projection":{"ProjectionType":"ALL"}},
      {"IndexName":"GSI2","KeySchema":[{"AttributeName":"GSI2PK","KeyType":"HASH"},{"AttributeName":"GSI2SK","KeyType":"RANGE"}],"Projection":{"ProjectionType":"ALL"}},
      {"IndexName":"GSI3","KeySchema":[{"AttributeName":"GSI3PK","KeyType":"HASH"},{"AttributeName":"GSI3SK","KeyType":"RANGE"}],"Projection":{"ProjectionType":"ALL"}},
      {"IndexName":"GSI4","KeySchema":[{"AttributeName":"GSI4PK","KeyType":"HASH"},{"AttributeName":"GSI4SK","KeyType":"RANGE"}],"Projection":{"ProjectionType":"ALL"}},
      {"IndexName":"GSI5","KeySchema":[{"AttributeName":"GSI5PK","KeyType":"HASH"},{"AttributeName":"GSI5SK","KeyType":"RANGE"}],"Projection":{"ProjectionType":"ALL"}},
      {"IndexName":"GSI6","KeySchema":[{"AttributeName":"GSI6PK","KeyType":"HASH"},{"AttributeName":"GSI6SK","KeyType":"RANGE"}],"Projection":{"ProjectionType":"ALL"}},
      {"IndexName":"GSI8","KeySchema":[{"AttributeName":"GSI8PK","KeyType":"HASH"},{"AttributeName":"GSI8SK","KeyType":"RANGE"}],"Projection":{"ProjectionType":"ALL"}}]' \
  --region us-east-1
```

### Key Gotchas
- The `api/scripts/` directory referenced in `package.json` (`npm run dynamodb:create-table`, `seed:categories`, `seed:admin`) **does not exist**. Use the AWS CLI command above to create the table.
- The `api/table-structure.json` file is **outdated** — it shows `user_id` as partition key, but code uses `PK`/`SK`. The code expects GSIs 1-6 and 8 (no GSI7).
- The `api/.env` must include `AWS_ENDPOINT_URL=http://localhost:8000` for DynamoDB Local to work. This is picked up by AWS SDK v3 automatically.
- S3 file uploads will fail locally (no local S3 emulator), but the core CRUD functionality works fine without it.
- The frontend `.eslintrc.json` file may not exist — create it with `{"extends": "next/core-web-vitals"}` if `npm run lint` prompts interactively.

### Starting Services
```bash
# Terminal 1: API (port 3001)
cd /workspace/api && npm run dev

# Terminal 2: Frontend (port 3000)
cd /workspace/frontend && npm run dev
```

### Running Tests & Lint
See `api/package.json` and `frontend/package.json` for available scripts. Key commands:
- **API lint**: `cd api && npm run check`
- **API tests**: `cd api && npx jest --forceExit`
- **Frontend lint**: `cd frontend && npm run lint`
- **Frontend tests**: `cd frontend && npm test -- --forceExit`

Note: Both projects have pre-existing lint errors and test failures that are part of the codebase.
