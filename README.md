# MediAI Research Platform

> **Enterprise-Grade Biomedical Intelligence System** - A comprehensive AI-powered research platform that integrates multiple biomedical data sources, advanced analytics, and natural language processing to revolutionize how medical research is conducted.

![MediAI Research Platform - Main Interface](public/bio-screenshot.png)

*The main interface showcases a modern, intuitive design with six core capabilities: Pharmacokinetics modeling, Clinical Trials analysis, Literature Analysis, Drug Interactions, Comparative Studies, and Deep Investigation. The platform integrates seamlessly with multiple authoritative data sources including PubMed, ClinicalTrials.gov, FDA DailyMed, WHO, and patent databases, providing researchers with a unified interface for comprehensive biomedical research.*

## About This Project

As a senior AI engineer, I've architected and developed this platform to address the critical challenges in biomedical research: fragmented data sources, complex analysis workflows, and the need for real-time intelligence. This system demonstrates advanced capabilities in:

- **AI/ML Engineering**: Integration of multiple LLM providers (OpenAI, Ollama, LM Studio) with intelligent fallback mechanisms
- **Full-Stack Development**: Next.js 15 with App Router, TypeScript, and modern React patterns
- **Data Engineering**: Unified API integration across multiple biomedical databases with intelligent caching and rate limiting
- **Security Architecture**: Sandboxed code execution, secure API key management, and HIPAA-compliant data handling
- **DevOps & Infrastructure**: Self-hosted deployment options, local database management, and containerization support

## Technical Architecture

### Core Technologies

**Frontend Stack:**
- **Next.js 15** with App Router - Server-side rendering and API routes
- **TypeScript** - Type-safe development with comprehensive type definitions
- **Tailwind CSS** - Utility-first styling with custom design system
- **shadcn/ui** - Accessible, customizable component library
- **Recharts** - Interactive data visualizations for clinical data

**AI & Machine Learning:**
- **OpenAI GPT-5** - Primary LLM with advanced function calling capabilities
- **Ollama Integration** - Local LLM inference for unlimited, private queries
- **LM Studio Integration** - Alternative local LLM provider with GUI support
- **Vercel AI SDK** - Streaming responses and chat management

**Backend & Data:**
- **Valyu API** - Unified biomedical data aggregation service
- **Daytona Sandboxes** - Secure, isolated Python code execution environment
- **SQLite** - Local database for self-hosted deployments
- **Supabase** - Cloud database option for production deployments

**Security & Infrastructure:**
- **Sandboxed Execution** - All Python code runs in isolated Daytona containers
- **API Key Encryption** - Secure credential management
- **HTTPS Enforcement** - All external API calls encrypted
- **HIPAA Compliance** - Architecture designed for healthcare data privacy

### Key Technical Features

#### 1. Multi-Provider LLM Architecture

The platform implements an intelligent LLM selection system with automatic fallback:

```
Local Models (Ollama/LM Studio) → OpenAI GPT-5 → Error Handling
```

This architecture ensures:
- **Unlimited Queries**: Local models provide cost-free, unlimited usage
- **Privacy**: Sensitive medical data never leaves your infrastructure
- **Reliability**: Automatic fallback to cloud models if local unavailable
- **Flexibility**: Users can switch providers dynamically via UI

![Ollama Local AI Integration](public/ollama.png)

*The Ollama integration enables researchers to run sophisticated AI models entirely on-premises. The visual design represents sequential processing and data flow, symbolizing how the platform processes complex biomedical queries through multiple layers of analysis. This local-first approach ensures complete data privacy and eliminates API costs for high-volume research workflows.*

#### 2. Comprehensive Biomedical Data Integration

The platform aggregates data from multiple authoritative sources:

- **PubMed** - Millions of peer-reviewed scientific papers
- **ClinicalTrials.gov** - Active and completed clinical trial data
- **FDA DailyMed** - Comprehensive drug labels and safety information
- **ArXiv & bioRxiv** - Preprint research papers
- **WHO Databases** - Global health data and guidelines
- **USPTO** - Medical device and pharmaceutical patents
- **Wikipedia Medical** - General medical knowledge base

![PubMed Integration](public/assets/banner/pubmed.png)

*The PubMed integration provides access to over 35 million citations from biomedical literature. The logo's design - featuring an open book with layered pages - represents the depth and breadth of scientific knowledge accessible through the platform. This integration enables researchers to perform comprehensive literature reviews, meta-analyses, and citation tracking within seconds.*

#### 3. Advanced Code Execution & Analytics

Secure Python execution environment for complex biomedical calculations:

- **Pharmacokinetic Modeling** - Drug absorption, distribution, metabolism calculations
- **Statistical Analysis** - Hypothesis testing, regression analysis, survival curves
- **Machine Learning Models** - Predictive analytics for clinical outcomes
- **Data Visualization** - Publication-ready charts and interactive dashboards
- **Custom Calculations** - User-defined formulas and algorithms

All code executes in isolated Daytona sandboxes with:
- Resource limits (CPU, memory, disk)
- Network restrictions
- Timeout protection
- Automatic cleanup

#### 4. Interactive Data Visualization

The platform generates dynamic, interactive charts for:

- **Clinical Trial Results** - Efficacy rates, adverse events, patient outcomes
- **Drug Comparisons** - Multi-drug efficacy analysis with side-by-side charts
- **Time-Series Data** - Patient progression, drug concentration curves
- **Statistical Distributions** - Population studies, biomarker distributions
- **Comparative Analysis** - Head-to-head drug comparisons

Charts are exportable in multiple formats (PNG, SVG, PDF) and can be embedded in research papers.

![LM Studio Alternative Local AI](public/lmstudio.png)

*LM Studio provides an alternative local AI solution with a user-friendly graphical interface. This integration demonstrates the platform's flexibility in supporting multiple local LLM providers, allowing researchers to choose their preferred interface - whether command-line (Ollama) or GUI-based (LM Studio). The platform automatically detects and manages both providers, ensuring seamless user experience regardless of technical preference.*

## Self-Hosted Deployment

### Prerequisites

- Node.js 18+ and npm/yarn
- Valyu API key (for biomedical data access)
- Daytona API key (for secure code execution)
- Ollama or LM Studio (optional, for local AI models)

### Installation Steps

1. **Install Dependencies**
   ```bash
   npm install
   ```

2. **Configure Environment Variables**

   Create `.env.local`:
   ```env
   NEXT_PUBLIC_APP_MODE=self-hosted
   VALYU_API_KEY=your-valyu-api-key
   DAYTONA_API_KEY=your-daytona-api-key
   DAYTONA_API_URL=https://api.daytona.io
   DAYTONA_TARGET=latest
   OLLAMA_BASE_URL=http://localhost:11434
   LMSTUDIO_BASE_URL=http://localhost:1234
   OPENAI_API_KEY=your-openai-api-key
   ```

3. **Start Development Server**
   ```bash
   npm run dev
   ```

4. **Access Application**
   - Navigate to `http://localhost:3000`
   - Auto-login as `dev@localhost` (self-hosted mode)
   - Full access to all features without authentication

### Local AI Setup

**Ollama (Recommended):**
1. Download from [ollama.com](https://ollama.com)
2. Install and start the service
3. Download model: `ollama pull qwen2.5:7b`
4. Platform automatically detects and uses it

**LM Studio (Alternative):**
1. Download from [lmstudio.ai](https://lmstudio.ai)
2. Download model: `qwen/qwen3-14b` or `google/gemma-3-12b`
3. Start server on port 1234
4. Configure context window to 8192+ tokens

## Example Use Cases

### Clinical Research
- "What are the latest Phase 3 clinical trials for CAR-T therapy in melanoma?"
- "Analyze efficacy rates of immunotherapy drugs in lung cancer patients"
- "Compare adverse event profiles between drug A and drug B"

### Literature Analysis
- "Find recent PubMed papers on CRISPR gene editing safety"
- "Perform meta-analysis on statin effectiveness in primary prevention"
- "Identify citation networks for precision medicine research"

### Drug Development
- "Calculate pharmacokinetic parameters for warfarin based on patient data"
- "Search for drug interactions between metformin and lisinopril"
- "Analyze FDA drug labels for contraindications in pregnancy"

### Data Analysis
- "Create a chart comparing COVID-19 vaccine efficacy rates"
- "Perform statistical analysis on clinical trial endpoints"
- "Generate publication-ready visualizations for research paper"

## Security & Privacy

- **Sandboxed Execution**: All Python code runs in isolated containers
- **No Data Storage**: Medical data not persisted unless explicitly saved
- **Encrypted Communications**: All API calls use HTTPS
- **Local-First Option**: Complete privacy with Ollama/LM Studio
- **HIPAA Architecture**: Designed for healthcare compliance requirements

## License

This project is licensed under the MIT License.

---

*Built with advanced AI engineering principles and modern full-stack architecture to empower biomedical researchers worldwide.*
