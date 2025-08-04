# WIBA: What Is Being Argued?

A comprehensive argument mining platform that detects, analyzes, and understands arguments in text using state-of-the-art machine learning models.

## 🎯 Overview

WIBA is a production-ready argument mining research platform that provides:
- **Argument Detection**: Identifies whether text contains argumentative content
- **Topic Extraction**: Extracts main topics being argued about
- **Stance Analysis**: Determines stance (favor/against/neutral) toward specific topics
- **Argument Discovery**: Finds argumentative segments in longer texts using advanced segmentation

The platform serves the research community through both a web interface at [wiba.dev](https://wiba.dev) and a comprehensive REST API.

## 🏗️ Architecture

### Core Components

```
/
├── interactive/          # Main web application and API server
├── wiba/                # Python client package
├── wibadetect/          # Argument detection model (Llama-3.2-3B + LoRA)
├── wibaextract/         # Topic extraction model (DSPy + vLLM)
├── llama_stance/        # Stance classification model (Llama-2-7B + LoRA)
├── prometheus/          # Monitoring and metrics
└── nltk_data/          # NLP language resources
```

### Model Architecture

**Hybrid Multi-Model System:**
1. **vLLM Service**: Serves base Llama-3.2-3B-Instruct for general language tasks
2. **Fine-tuned Models**: Specialized models for classification tasks
3. **DSPy Integration**: Structured reasoning workflows for topic extraction

## 🚀 Quick Start

### Prerequisites

- Python 3.12+
- CUDA-capable GPU (recommended)
- 16GB+ GPU memory for full model deployment

### Installation

1. **Clone the repository**
```bash
git clone <repository-url>
cd wiba-platform
```

2. **Install dependencies**
```bash
cd interactive
pip install -r requirements.txt
```

3. **Start vLLM service**
```bash
python -m vllm.entrypoints.openai.api_server \
  --model meta-llama/Llama-3.2-3B-Instruct \
  --host 0.0.0.0 --port 8000 \
  --gpu-memory-utilization 0.6
```

4. **Launch WIBA platform**
```bash
python main.py
```

The platform will be available at `http://localhost:5000`

### Using the Python Client

```python
from wiba import WIBA

# Initialize client
client = WIBA(api_token="your_api_token")

# Detect arguments
result = client.detect("Climate change requires immediate action.")
print(result.is_argument)  # True
print(result.confidence)   # 0.89

# Extract topics
topic = client.extract("We must invest in renewable energy now.")
print(topic.topic)  # "renewable energy"

# Analyze stance
stance = client.stance("Solar power is expensive", "renewable energy")
print(stance.stance)  # "Against"

# Discover arguments in longer text
segments = client.discover_arguments(long_text)
for segment in segments:
    print(f"Argument: {segment.text} (confidence: {segment.confidence})")
```

## 🔧 API Endpoints

### Core WIBA Functions

- **POST** `/api/detect` - Argument detection
- **POST** `/api/extract` - Topic extraction  
- **POST** `/api/stance` - Stance classification
- **POST** `/api/discover_arguments` - Argument discovery with segmentation

### User Management

- **POST** `/api/register` - User registration
- **POST** `/api/login` - Authentication
- **GET** `/api/profile` - User profile and statistics

### Monitoring

- **GET** `/health` - Health check
- **GET** `/metrics` - Prometheus metrics

## 🎛️ Configuration

### Environment Variables

```bash
# Database Configuration
DATABASE_URL=postgresql://user:pass@localhost/wiba
SQLALCHEMY_ENGINE_OPTIONS='{"pool_size": 20, "max_overflow": 10}'

# API Configuration
ADMIN_API_TOKEN=your_secure_admin_token
CORS_ORIGINS=https://wiba.dev,http://localhost:3000

# Model Paths
WIBADETECT_MODEL_PATH=/home/arman/wibadetect
WIBAEXTRACT_MODEL_PATH=/home/arman/wibaextract
STANCE_MODEL_PATH=/home/arman/llama_stance

# vLLM Service
VLLM_API_BASE=http://localhost:8000/v1
```

### Model Configuration

Models are automatically loaded on first use with optimized settings:
- **4-bit quantization** for memory efficiency
- **GPU memory management** with automatic cleanup
- **Connection pooling** for vLLM integration
- **Batch processing** with configurable sizes

## 📊 Monitoring

### Prometheus Metrics

The platform exports comprehensive metrics:
- Request counts per endpoint
- Response times and error rates
- Model inference latencies
- User activity statistics
- Database connection health

### Health Checks

- **Database connectivity** validation
- **Model loading** status
- **vLLM service** availability
- **GPU memory** monitoring

## 🔒 Security

### Authentication & Authorization
- **API token-based** authentication
- **bcrypt password** hashing
- **Rate limiting** per user/token
- **Admin token** for system management

### Data Security
- **PGP encryption** for email communications
- **DKIM signing** for email authentication
- **SSL/TLS certificates** (Cloudflare CA)
- **CORS protection** with configurable origins

### Privacy
- **Request ID tracking** for audit trails
- **Statistics anonymization** options
- **Token-based access** without user identification

## 🧪 Testing

### Running Tests

```bash
cd interactive
python test_client.py
```

**Test Coverage:**
- Error handling validation
- Performance benchmarking
- Single/batch/DataFrame input testing
- Real-world dataset validation (Congressional hearings)
- Speed benchmarks (samples per second)

### Test Datasets

- `hearings_abortion_small.csv` - Congressional hearing transcripts
- `discover_arguments_*.csv` - Argument discovery validation data

## 📈 Performance

### Benchmarks

- **Argument Detection**: ~50 texts/second (batch processing)
- **Topic Extraction**: ~20 texts/second (LLM-based)
- **Stance Analysis**: ~40 texts/second (classification)
- **Argument Discovery**: ~5 documents/second (complex segmentation)

### Optimization Features

- **Batch processing** with configurable sizes
- **Connection pooling** for database and API calls
- **Model caching** with shared pipelines
- **GPU memory optimization** with automatic cleanup
- **Quantization** (4-bit) for memory efficiency

## 🔄 Deployment

### Production Deployment

1. **Database Setup**
```bash
# PostgreSQL with optimized settings
CREATE DATABASE wiba;
# Configure connection pooling and timeouts
```

2. **Model Deployment**
```bash
# Start vLLM service
systemctl start vllm-service

# Launch WIBA platform
systemctl start wiba-platform
```

3. **Monitoring Setup**
```bash
# Start Prometheus
systemctl start prometheus

# Configure Grafana dashboards
```

### Docker Support

The platform includes configurations for containerized deployment with:
- Multi-stage builds for optimized images
- GPU runtime support for model inference
- Health checks and restart policies
- Volume mounts for model persistence

## 📚 Research & Citations

WIBA is built on academic research in computational argumentation. If you use this platform in research, please cite:

```bibtex
@article{wiba2024,
  title={WIBA: What Is Being Argued? A Comprehensive Argument Mining Platform},
  author={[Authors]},
  journal={[Journal]},
  year={2024}
}
```

## 🤝 Contributing

### Development Setup

1. **Fork the repository**
2. **Create feature branch**: `git checkout -b feature/new-feature`
3. **Install development dependencies**: `pip install -r requirements-dev.txt`
4. **Run tests**: `python test_client.py`
5. **Submit pull request** with comprehensive description

### Code Standards

- **Python 3.12+** compatibility
- **Type hints** for all functions
- **Comprehensive error handling**
- **Performance optimization** considerations
- **Security best practices**

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

- **Documentation**: [wiba.dev/docs](https://wiba.dev/docs)
- **Issues**: GitHub Issues tracker
- **Research Questions**: Contact the research team
- **Commercial Support**: Available upon request

## 🎉 Acknowledgments

- **Research Team**: University of California, Riverside
- **Model Providers**: Meta AI (Llama models)
- **Infrastructure**: Cloudflare, Prometheus, vLLM
- **Community**: Open source contributors and researchers

---
