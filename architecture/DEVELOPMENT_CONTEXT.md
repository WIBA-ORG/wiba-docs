# WIBA Platform Development Context

This document contains comprehensive technical context for collaborative development of the WIBA (What Is Being Argued?) argument mining platform.

## 🏗️ System Architecture Overview

### High-Level Architecture
```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Web Interface │    │   REST API       │    │   Model Layer   │
│   (Flask/HTML)  │◄──►│   (FastAPI)      │◄──►│   (3 Models)    │
└─────────────────┘    └──────────────────┘    └─────────────────┘
         │                       │                       │
         ▼                       ▼                       ▼
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Static Assets │    │   Database       │    │   vLLM Service  │
│   (CSS/JS/Imgs) │    │   (PostgreSQL)   │    │   (OpenAI API)  │
└─────────────────┘    └──────────────────┘    └─────────────────┘
```

### Core Components Location Map

| Component | Path | Purpose | Key Files |
|-----------|------|---------|-----------|
| **Main API Server** | `/interactive/` | Core application logic | `main.py` (29k+ lines) |
| **Python Package** | `/wiba/` | Client library distribution | `wiba/__init__.py` |
| **Argument Detection** | `/wibadetect/` | Binary argument classifier | LoRA adapter configs |
| **Topic Extraction** | `/wibaextract/` | Topic extraction via DSPy | `program.pkl` |
| **Stance Classification** | `/llama_stance/` | 3-class stance detector | LoRA adapter configs |
| **Monitoring** | `/prometheus/` | Metrics collection | `prometheus.yml` |
| **NLP Resources** | `/nltk_data/` | Language processing data | Tokenizers, models |

## 🔧 Technical Implementation Details

### Model Architecture Deep Dive

#### 1. WIBA-Detect (Argument Detection)
```python
# Model Configuration
{
    "base_model": "meta-llama/Llama-3.2-3B-Instruct",
    "task_type": "SEQ_CLS",
    "peft_type": "LORA",
    "r": 32,
    "lora_alpha": 64,
    "lora_dropout": 0.1,
    "target_modules": ["v_proj", "up_proj", "o_proj", "k_proj", "q_proj", "gate_proj", "down_proj"],
    "bias": "none"
}

# Loading Strategy
model = AutoModelForSequenceClassification.from_pretrained(
    model_path,
    quantization_config=BitsAndBytesConfig(load_in_4bit=True),
    device_map="balanced_low_0"
)
```

#### 2. WIBA-Extract (Topic Extraction)
```python
# DSPy Configuration
{
    "dspy_version": "2.6.2",
    "serialization": "cloudpickle_3.1",
    "lm_config": {
        "model": "openai/meta-llama/Llama-3.2-3B-Instruct",
        "api_base": "http://0.0.0.0:8000/v1/",
        "api_key": "EMPTY"
    }
}

# Program Structure
class TopicExtractor(dspy.Signature):
    text = dspy.InputField(desc="Input text containing an argument")
    topic = dspy.OutputField(desc="Main topic being argued about")
```

#### 3. WIBA-Stance (Stance Classification)
```python
# Model Configuration
{
    "base_model": "NousResearch/Llama-2-7b-hf",
    "task_type": "SEQ_CLS",
    "peft_type": "LORA",
    "r": 8,
    "lora_alpha": 32,
    "lora_dropout": 0.05,
    "num_labels": 3,  # No Argument, Favor, Against
    "target_modules": ["score", "down_proj", "q_proj", "v_proj", "o_proj", "k_proj", "gate_proj", "up_proj"]
}
```

### Database Schema

#### Users Table
```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    name VARCHAR(255),
    password_hash VARCHAR(255) NOT NULL,
    organization VARCHAR(255),
    use_case TEXT,
    api_token VARCHAR(255) UNIQUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_email (email),
    INDEX idx_api_token (api_token)
);
```

#### User Statistics Table
```sql
CREATE TABLE user_statistics (
    id SERIAL PRIMARY KEY,
    user_id INTEGER REFERENCES users(id),
    total_requests INTEGER DEFAULT 0,
    total_texts_processed INTEGER DEFAULT 0,
    method_calls JSON,  -- {"detect": 150, "extract": 75, "stance": 50, "discover_arguments": 25}
    last_request TIMESTAMP,
    errors_encountered INTEGER DEFAULT 0,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);
```

### API Endpoint Specifications

#### Core WIBA Endpoints

**1. `/api/detect` - Argument Detection**
```json
{
  "method": "POST",
  "input": {
    "texts": ["string"] | "string",
    "batch_size": 16
  },
  "output": {
    "results": [{
      "text": "string",
      "is_argument": boolean,
      "confidence": float,
      "prediction": "Argument" | "NoArgument"
    }]
  }
}
```

**2. `/api/extract` - Topic Extraction**
```json
{
  "method": "POST",
  "input": {
    "texts": ["string"] | "string"
  },
  "output": {
    "results": [{
      "text": "string",
      "topic": "string",
      "reasoning": "string"
    }]
  }
}
```

**3. `/api/stance` - Stance Classification**
```json
{
  "method": "POST",
  "input": {
    "texts": ["string"] | "string",
    "topics": ["string"] | "string"
  },
  "output": {
    "results": [{
      "text": "string",
      "topic": "string",
      "stance": "NoArgument" | "ArgumentInFavor" | "ArgumentAgainst",
      "confidence": float
    }]
  }
}
```

**4. `/api/discover_arguments` - Advanced Argument Discovery**
```json
{
  "method": "POST",
  "input": {
    "text": "string",
    "window_size": 3,
    "step_size": 1,
    "min_segment_length": 10
  },
  "output": {
    "segments": [{
      "text": "string",
      "start_position": int,
      "end_position": int,
      "confidence": float,
      "sentence_count": int,
      "is_argument": boolean
    }],
    "statistics": {
      "total_segments": int,
      "argument_segments": int,
      "coverage_percentage": float
    }
  }
}
```

### Security Implementation

#### Authentication Flow
```python
def get_api_token():
    # 1. Check X-API-Token header
    api_token = request.headers.get('X-API-Token')
    
    # 2. Validate against database
    user = User.query.filter_by(api_token=api_token).first()
    
    # 3. Fallback to demo tokens for web interface
    if not user and api_token not in API_TOKENS:
        api_token = generate_demo_token()
    
    return api_token
```

#### Rate Limiting
```python
# Per-user rate limiting configuration
RATE_LIMITS = {
    'default': '1000/hour',
    'premium': '10000/hour',
    'admin': 'unlimited'
}
```

#### Encryption Systems
- **PGP Email Encryption**: Full GPG keyring in `/interactive/keys/`
- **DKIM Email Signing**: RSA-4096 private key for authentication
- **SSL/TLS**: Cloudflare CA certificate for secure connections
- **Password Security**: bcrypt hashing with salt

### Performance Optimization

#### GPU Memory Management
```python
def cleanup_gpu_memory():
    """Aggressive GPU memory cleanup"""
    if torch.cuda.is_available():
        torch.cuda.empty_cache()
        torch.cuda.synchronize()
        gc.collect()

# Memory allocation strategy
device_map = {
    "balanced_low_0": "cuda:0",  # Spread across available GPUs
    "max_memory": {0: "8GiB"}    # Limit per GPU
}
```

#### Database Connection Pooling
```python
SQLALCHEMY_ENGINE_OPTIONS = {
    'pool_size': 20,
    'max_overflow': 10,
    'pool_timeout': 30,
    'pool_recycle': 1800,
    'pool_pre_ping': True
}
```

#### Batch Processing Strategy
```python
# Optimized batch sizes by model type
BATCH_SIZES = {
    'detect': 16,      # Fast classification
    'extract': 4,      # LLM-based, memory intensive
    'stance': 8,       # Medium complexity
    'discover': 1      # Complex segmentation
}
```

### Model Loading and Initialization

#### Initialization Sequence
```python
# 1. Load detection model (fast startup)
wibadetect_pipeline = load_detection_model()

# 2. Initialize DSPy program (requires vLLM)
wibaextract_program = load_dspy_program()

# 3. Load stance model (larger model)
stance_pipeline = load_stance_model()

# 4. Setup LLM client for extraction
dspy.configure(lm=dspy.LM(
    model="openai/meta-llama/Llama-3.2-3B-Instruct",
    api_base="http://localhost:8000/v1",
    api_key="EMPTY"
))
```

### Argument Discovery Algorithm

#### Segmentation Strategy
```python
def discover_arguments_algorithm(text, window_size=3, step_size=1):
    # Step 1: Sentence tokenization
    sentences = nltk.sent_tokenize(text)
    
    # Step 2: Create overlapping windows
    windows = create_sliding_windows(sentences, window_size, step_size)
    
    # Step 3: Batch argument detection
    detection_results = batch_detect(windows)
    
    # Step 4: Calculate dynamic thresholds
    thresholds = calculate_thresholds(detection_results)
    
    # Step 5: Segment boundary optimization
    segments = optimize_boundaries(detection_results, thresholds)
    
    # Step 6: Merge adjacent high-confidence segments
    merged_segments = merge_segments(segments, thresholds['merge'])
    
    return merged_segments
```

#### Dynamic Threshold Calculation
```python
def calculate_thresholds(scores):
    argument_scores = [s['confidence'] for s in scores if s['is_argument']]
    if len(argument_scores) < 2:
        return {'expansion': 0.4, 'merge': 0.5}
    
    mean_conf = mean(argument_scores)
    std_dev = stdev(argument_scores)
    
    return {
        'expansion': max(0.4, mean_conf - std_dev),
        'merge': max(0.5, mean_conf - (std_dev * 0.5))
    }
```

### Monitoring and Metrics

#### Prometheus Metrics Configuration
```yaml
# prometheus.yml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'wiba-api'
    static_configs:
      - targets: ['wiba.dev:80']
    scrape_interval: 5s
    metrics_path: /metrics
```

#### Custom Metrics
```python
# Request metrics
wiba_requests_total = Counter('wiba_requests_total', 'Total WIBA API requests', ['method', 'endpoint'])
wiba_request_duration = Histogram('wiba_request_duration_seconds', 'Request duration')
wiba_errors_total = Counter('wiba_errors_total', 'Total errors', ['error_type'])

# Model metrics  
model_inference_duration = Histogram('model_inference_duration_seconds', 'Model inference time', ['model'])
gpu_memory_usage = Gauge('gpu_memory_usage_bytes', 'GPU memory usage')
```

### Testing Framework

#### Test Categories
```python
# 1. Unit Tests
def test_argument_detection():
    """Test basic argument detection functionality"""
    
# 2. Integration Tests  
def test_full_pipeline():
    """Test complete argument mining pipeline"""
    
# 3. Performance Tests
def test_batch_processing_speed():
    """Benchmark batch processing performance"""
    
# 4. Error Handling Tests
def test_malformed_input_handling():
    """Test graceful error handling"""
```

#### Test Data Management
- **Congressional Hearings**: `hearings_abortion_small.csv` (real-world test data)
- **Synthetic Arguments**: Generated test cases for edge cases
- **Performance Benchmarks**: Standardized datasets for speed testing

### Deployment Configuration

#### vLLM Service Configuration
```bash
# Production vLLM startup
python -m vllm.entrypoints.openai.api_server \
  --model meta-llama/Llama-3.2-3B-Instruct \
  --host 0.0.0.0 \
  --port 8000 \
  --gpu-memory-utilization 0.6 \
  --max-model-len 8192 \
  --tensor-parallel-size 1 \
  --served-model-name openai/meta-llama/Llama-3.2-3B-Instruct
```

#### Systemd Service Files
```ini
# /etc/systemd/system/wiba-platform.service
[Unit]
Description=WIBA Argument Mining Platform
After=network.target postgresql.service

[Service]
Type=simple
User=wiba
WorkingDirectory=/home/arman/interactive
ExecStart=/usr/bin/python3 main.py
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

### Development Workflow

#### Code Organization Principles
1. **Separation of Concerns**: Models, API, web interface clearly separated
2. **Configuration Management**: Environment-based configuration
3. **Error Handling**: Comprehensive exception handling at all levels
4. **Logging**: Structured logging with request IDs
5. **Documentation**: Inline documentation and API schemas

#### Key Development Files
- **`/interactive/main.py`**: Core application logic (29k+ lines)
- **`/interactive/wiba.py`**: Python client library (900+ lines)  
- **`/interactive/test_client.py`**: Comprehensive test suite (266 lines)
- **`/interactive/secure_email.py`**: Email security utilities
- **`/interactive/fastapi_app/main.py`**: Alternative FastAPI implementation

#### Git Workflow Recommendations
```bash
# Feature development
git checkout -b feature/new-functionality
git commit -m "Add new argument discovery algorithm"

# Testing
python test_client.py
python -m pytest tests/

# Documentation
# Update README.md and DEVELOPMENT_CONTEXT.md as needed
```

### Common Issues and Solutions

#### Model Loading Issues
```python
# Issue: GPU memory overflow
# Solution: Reduce batch size or enable quantization
quantization_config = BitsAndBytesConfig(
    load_in_4bit=True,
    bnb_4bit_compute_dtype=torch.float16
)
```

#### API Performance Issues  
```python
# Issue: Slow response times
# Solution: Implement connection pooling and batch processing
session = requests.Session()
adapter = HTTPAdapter(pool_connections=10, pool_maxsize=20)
session.mount('http://', adapter)
```

#### Database Connection Issues
```python
# Issue: Connection timeouts
# Solution: Implement connection health checks
@retry(stop=stop_after_attempt(3), wait=wait_exponential(multiplier=1, min=4, max=10))
def execute_with_retry(query):
    return db.session.execute(query)
```

## 🔄 Future Development Roadmap

### Immediate Priorities
1. **Model Performance**: Optimize inference speed and memory usage
2. **API Enhancements**: Add batch processing improvements
3. **Monitoring**: Expand metrics collection and alerting
4. **Documentation**: API documentation and user guides

### Medium-term Goals
1. **Multi-language Support**: Extend beyond English
2. **Advanced Analytics**: User behavior and model performance analytics
3. **Scalability**: Multi-GPU and distributed processing
4. **Integration**: Third-party service integrations

### Long-term Vision
1. **Research Platform**: Advanced argument mining research tools
2. **Commercial Features**: Enterprise-grade features and support
3. **Community**: Open-source contributions and ecosystem
4. **Innovation**: Next-generation argument mining algorithms

This context document should provide comprehensive technical understanding for collaborative development of the WIBA platform.