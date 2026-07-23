# Chapter 9: OpenAPI & API Specifications

## Why Specifications Matter

An API without a specification is a contract written on a napkin. OpenAPI (formerly Swagger) provides a machine-readable, language-agnostic description of your REST API that serves as the single source of truth for documentation, code generation, testing, and governance.

Teams without specs spend 30-40% of integration time debugging mismatched expectations. With a spec, the contract is explicit, versioned, and enforceable.

---

## OpenAPI 3.x Structure

An OpenAPI document has a well-defined structure:

```yaml
openapi: 3.1.0
info:
  title: Order Service API
  version: 1.4.0
  description: Manages customer orders and fulfillment
  contact:
    email: platform-team@company.com

servers:
  - url: https://api.example.com/v1
    description: Production
  - url: https://staging-api.example.com/v1
    description: Staging

paths:
  /orders:
    get:
      summary: List orders
      operationId: listOrders
      tags: [Orders]
      parameters:
        - name: cursor
          in: query
          schema:
            type: string
          description: Pagination cursor from previous response
        - name: limit
          in: query
          schema:
            type: integer
            default: 20
            maximum: 100
      responses:
        '200':
          description: Paginated list of orders
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/OrderListResponse'
        '401':
          $ref: '#/components/responses/Unauthorized'

    post:
      summary: Create order
      operationId: createOrder
      tags: [Orders]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateOrderRequest'
      responses:
        '201':
          description: Order created
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Order'
        '422':
          $ref: '#/components/responses/ValidationError'

components:
  schemas:
    Order:
      type: object
      required: [id, status, total_cents, created_at]
      properties:
        id:
          type: string
          format: uuid
        status:
          type: string
          enum: [pending, confirmed, shipped, delivered, cancelled]
        total_cents:
          type: integer
          description: Total in cents to avoid floating-point issues
        created_at:
          type: string
          format: date-time

    CreateOrderRequest:
      type: object
      required: [items]
      properties:
        items:
          type: array
          minItems: 1
          items:
            $ref: '#/components/schemas/OrderItem'
        idempotency_key:
          type: string
          format: uuid
          description: Client-generated key for idempotent creation

  responses:
    Unauthorized:
      description: Authentication required
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ErrorResponse'

  securitySchemes:
    BearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT

security:
  - BearerAuth: []
```

---

## Spec-First vs Code-First

Two workflows exist for maintaining API specifications:

### Spec-First (Design-First)

1. Write the OpenAPI spec
2. Review the spec (like a code review)
3. Generate server stubs and client SDKs
4. Implement the handlers

**Advantages:**
- Forces API design discussion before coding
- Frontend and backend can work in parallel (mock from spec)
- Spec is always the source of truth
- Breaking changes caught during review, not in production

**Disadvantages:**
- Slower to start
- Spec drift if developers skip the spec and edit handlers directly

### Code-First

1. Write the API code with annotations/decorators
2. Generate the spec from code (e.g., FastAPI, Spring OpenAPI, NestJS)
3. Spec is a build artifact

**Advantages:**
- Faster to start
- Spec always matches code (generated)
- Natural for frameworks with built-in spec generation (FastAPI, Django Ninja)

**Disadvantages:**
- API design happens in code, making it harder to review holistically
- Breaking changes discovered late (when spec diff is generated)

### Recommendation

- **Spec-first** for public APIs, platform teams, and APIs consumed by multiple teams
- **Code-first** for internal microservices where the framework auto-generates specs (FastAPI, NestJS)
- **Either way**: the spec must exist, be versioned, and be part of CI

---

## Code Generation

The primary value of a machine-readable spec is automation:

### Server Stubs
```bash
# Generate Python server from spec
openapi-generator generate \
  -i api.yaml \
  -g python-flask \
  -o ./server

# Generate Go server
openapi-generator generate \
  -i api.yaml \
  -g go-gin-server \
  -o ./server
```

### Client SDKs
```bash
# Generate TypeScript client for frontend
openapi-generator generate \
  -i api.yaml \
  -g typescript-axios \
  -o ./client

# Generate Python client for service-to-service
openapi-generator generate \
  -i api.yaml \
  -g python \
  -o ./client
```

### Framework-Native Generation (Code-First)

```python
# FastAPI — spec auto-generated at /openapi.json
from fastapi import FastAPI

app = FastAPI(title="Order Service", version="1.4.0")

@app.post("/orders", response_model=Order, status_code=201)
async def create_order(request: CreateOrderRequest):
    ...

# Visit http://localhost:8000/docs for Swagger UI
# Visit http://localhost:8000/redoc for ReDoc
```

---

## Contract Testing

The spec enables automated contract testing — verifying that your API implementation matches the specification:

### Request/Response Validation

```python
# Using openapi-core (Python)
from openapi_core import OpenAPI

api = OpenAPI.from_file_path("api.yaml")

# Validate request
result = api.validate_request(request)
if result.errors:
    raise ContractViolation(result.errors)

# Validate response
result = api.validate_response(request, response)
if result.errors:
    raise ContractViolation(result.errors)
```

### CI Pipeline Integration

```yaml
# .github/workflows/api-contract.yml
- name: Lint OpenAPI spec
  run: npx @stoplight/spectral-cli lint api.yaml

- name: Check for breaking changes
  run: npx openapi-diff base.yaml api.yaml --fail-on-breaking

- name: Run contract tests
  run: npx dredd api.yaml http://localhost:8000
```

### Breaking Change Detection

Breaking changes that should fail CI:

| Change | Breaking? | Safe Alternative |
|--------|-----------|-----------------|
| Remove endpoint | Yes | Deprecate, sunset |
| Remove response field | Yes | Keep field, return null |
| Add required request field | Yes | Make optional with default |
| Change field type | Yes | New field, deprecate old |
| Narrow enum values | Yes | Keep old values valid |
| Add optional request field | No | — |
| Add response field | No | — |
| Add new endpoint | No | — |
| Widen enum values | No | — |

---

## API Documentation

OpenAPI specs power interactive documentation:

### Swagger UI
- Interactive: try endpoints directly from the browser
- Shows request/response schemas, auth requirements, examples
- Self-hosted or via SwaggerHub

### ReDoc
- Clean, three-panel layout (navigation, docs, schema)
- Better for reading (Swagger UI better for testing)
- Generates static HTML for hosting

### Stoplight
- Visual API design tool
- Mock server from spec
- Style guide enforcement

### Documentation Best Practices

```yaml
# Good: descriptive, with examples
paths:
  /orders/{order_id}:
    get:
      summary: Get order by ID
      description: |
        Returns a single order including all line items.
        Returns 404 if the order doesn't exist or belongs to another user.
      parameters:
        - name: order_id
          in: path
          required: true
          schema:
            type: string
            format: uuid
          example: "550e8400-e29b-41d4-a716-446655440000"
      responses:
        '200':
          description: Order found
          content:
            application/json:
              example:
                id: "550e8400-e29b-41d4-a716-446655440000"
                status: "confirmed"
                total_cents: 4999
                created_at: "2026-01-15T10:30:00Z"
```

---

## API Governance at Scale

Large organizations need governance to keep APIs consistent:

### Style Guides (Spectral Rules)

```yaml
# .spectral.yml — enforce API standards
extends: spectral:oas
rules:
  operation-operationId:
    severity: error
    description: Every operation must have an operationId
  
  snake-case-properties:
    severity: error
    given: "$.components.schemas..properties.*~"
    then:
      function: casing
      functionOptions:
        type: snake

  pagination-required:
    severity: warn
    description: List endpoints should support pagination
    given: "$.paths.*.get.parameters"
    then:
      function: schema
      functionOptions:
        schema:
          contains:
            properties:
              name:
                const: cursor

  no-numeric-ids:
    severity: warn
    description: Use UUIDs, not auto-increment IDs
    given: "$.components.schemas..properties.id"
    then:
      field: format
      function: enumeration
      functionOptions:
        values: [uuid]
```

### API Registry

For organizations with 50+ services:

- **Central spec registry**: all service specs in one repo or catalog (Backstage, Stoplight)
- **Versioned specs**: tag specs alongside code releases
- **Dependency tracking**: know which services consume which APIs
- **Deprecation tracking**: automated alerts when consumed APIs are deprecated

---

## Spec Design Patterns

### Pagination in Spec

```yaml
OrderListResponse:
  type: object
  properties:
    data:
      type: array
      items:
        $ref: '#/components/schemas/Order'
    meta:
      type: object
      properties:
        next_cursor:
          type: string
          nullable: true
          description: Null when no more pages
        has_more:
          type: boolean
```

### Error Response Standard (RFC 7807)

```yaml
ErrorResponse:
  type: object
  required: [type, title, status]
  properties:
    type:
      type: string
      format: uri
      example: "https://api.example.com/errors/validation"
    title:
      type: string
      example: "Validation Error"
    status:
      type: integer
      example: 422
    detail:
      type: string
      example: "Field 'email' must be a valid email address"
    request_id:
      type: string
      format: uuid
```

### Polymorphism (discriminator)

```yaml
Notification:
  oneOf:
    - $ref: '#/components/schemas/EmailNotification'
    - $ref: '#/components/schemas/PushNotification'
    - $ref: '#/components/schemas/SMSNotification'
  discriminator:
    propertyName: channel
    mapping:
      email: '#/components/schemas/EmailNotification'
      push: '#/components/schemas/PushNotification'
      sms: '#/components/schemas/SMSNotification'
```

---

## Interview Insight

**Q: How do you ensure API consistency across 20 microservices?**

A: Three layers: (1) OpenAPI spec required for every service, stored in a central registry. (2) Spectral linting rules enforce naming conventions, pagination, error formats, and auth patterns in CI — PR fails if spec violates style guide. (3) Breaking change detection (openapi-diff) blocks merges that would break consumers. The spec is reviewed like code, and client SDKs are auto-generated from it.

**Q: Spec-first or code-first?**

A: Spec-first for public and platform APIs — forces design discussion before coding, and frontend can mock from the spec immediately. Code-first for internal services using frameworks like FastAPI that auto-generate accurate specs. The rule is: a spec must exist, however it's produced.

---

## Key Takeaways

1. **Every API needs a machine-readable spec** — OpenAPI 3.x is the standard
2. **Spec-first** for public/platform APIs, **code-first** for internal services with auto-generation
3. **CI enforcement**: lint (Spectral), breaking change detection (openapi-diff), contract testing (Dredd)
4. **Generate, don't write**: client SDKs, documentation, mock servers — all from the spec
5. **Governance at scale**: style guides + central registry + deprecation tracking
