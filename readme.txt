CREATE TABLE applications (
  app_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  app_name VARCHAR(100) NOT NULL,
  api_key VARCHAR(255) UNIQUE NOT NULL,
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE http_traffic (
  id BIGSERIAL PRIMARY KEY,
  app_id UUID REFERENCES applications(app_id),
  timestamp TIMESTAMP DEFAULT NOW(),
  method VARCHAR(10),
  url TEXT,
  status_code INT,
  request_headers JSONB,
  request_body BYTEA,
  response_headers JSONB,
  response_body BYTEA,
  content_type VARCHAR(100),
  duration_ms INT,
  has_attachment BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE http_attachments (
  id BIGSERIAL PRIMARY KEY,
  http_traffic_id BIGINT REFERENCES http_traffic(id),
  direction VARCHAR(10) CHECK (direction IN ('request','response')),
  filename VARCHAR(255),
  mime_type VARCHAR(100),
  storage_path TEXT,
  size_bytes BIGINT,
  created_at TIMESTAMP DEFAULT NOW()
);


{
  "app_key": "abc123",
  "method": "POST",
  "url": "https://api.service.com/users",
  "status_code": 200,
  "request_headers": {"Content-Type": "application/json"},
  "request_body": "{\"user\":\"john\"}",
  "response_headers": {"Content-Type": "application/json"},
  "response_body": "{\"status\":\"ok\"}",
  "duration_ms": 123
}
