# Pipeline Visualizers

Lightweight, standalone HTML tools for visualizing CI/CD pipeline YAML files. No installation, no dependencies, no backend required - just open and use!

## 🎯 What is This?

These are single-file HTML applications that provide **easy-to-use visual representations of CI/CD pipelines**. They parse your pipeline YAML files and generate interactive diagrams showing stages/jobs, steps, dependencies, and approval gates - all running entirely in your browser.

### Available Visualizers

- **`ado-pipeline-visualization.html`** - Azure DevOps Pipelines
- **`gha-pipeline-visualization.html`** - GitHub Actions Workflows

Perfect for:
- 📊 Understanding complex pipeline structures
- 🔍 Reviewing pipeline configurations before deployment
- 📚 Documentation and presentations
- 🎓 Learning Azure DevOps pipeline architecture
- 👥 Team collaboration and code reviews

## ✨ Features

- **🚀 Zero Installation** - Just download and open in any modern browser
- **📁 Drag & Drop** - Select any Azure DevOps YAML file to visualize
- **🎨 Interactive Diagrams** - Visual flowcharts with Mermaid.js
- **🔍 Detailed Step View** - Click any step to see its code, inputs, and configuration
- **📊 Comprehensive Display** - Shows stages, jobs, steps, dependencies, and approval gates
- **⚡ Fast & Lightweight** - Runs entirely client-side with no server required
- **🔒 Secure** - Your pipeline files never leave your machine
- **🎭 Smart Detection** - Automatically identifies step types with icons
- **📋 Full Context** - View scripts, environment variables, conditions, and all configuration

## 🚀 How to Use

### Quick Start

**For Azure DevOps Pipelines:**
1. **Download** the `ado-pipeline-visualization.html` file
2. **Open** it in your web browser (Chrome, Edge, Firefox, Safari)
3. **Click** the "Choose YAML File" button
4. **Select** your Azure DevOps pipeline YAML file
5. **Explore** the interactive visualization!

**For GitHub Actions Workflows:**
1. **Download** the `gha-pipeline-visualization.html` file
2. **Open** it in your web browser
3. **Click** the "Choose YAML File" button
4. **Select** your GitHub Actions workflow YAML file (typically from `.github/workflows/`)
5. **Explore** the interactive visualization!

### Using the Visu/jobs** displayed in colored sections
- Each stage/job shows its **steps**
- **Dependencies** between stages and jobs are clearly marked
- **Manual approval gates** are highlighted with timeout information (Azure DevOps)
- **Job dependencies** with `needs:` are visualized (GitHub Actions)

#### Inspect Step Details
- **Click on any step** in the pipeline
- A modal window will display:
  - 💻 **Script/Code** - The actual commands being executed
  - 📝 **Display Name** - Step description
  - ⚙️ **Actions/Tasks** - GitHub Actions or Azure DevOps tasks being used
  - 📁 **Working Directory** - Execution context
  - 🌐 **Environment Variables** - Runtime variables
  - 📥 **
#### Inspect Step Details
- **Click on any step** in the pipeline
- A modal window will display:
  - 💻 **Script/Code** - The actual commands being executed
  - 📝 **Display Name** - Step description
  - 📁 **Working Directory** - Execution context
  - 🌐 **Environment Variables** - Runtime variables
  - ⚙️ **Task Inputs** - All configuration parameters
  - 🔀 **Conditions** - When the step runs
  - ⏱️ **Timeouts** - Time limits
  - 🔍 **Raw JSON** - Complete step data for advanced inspection

#### Close Details
- Click the **X** button
- Click **outside the modal**
- Press **ESC** key

## 📋 Requirements

- Any modern web browser (Chrome 90+, Edge 90+, Firefox 88+, Safari 14+)
- JavaScript enabled
- No internet connection required after initial load (CDN libraries are used)

## 🔧 Technical Details

### Built With
- Pure HTML5, CSS3, and JavaScript

**Azure DevOps Pipelines** (`ado-pipeline-visualization.html`) supports:
- Stages, jobs, and steps
- Script tasks and built-in tasks
- PowerShell and Bash scripts
- Manual validation/approval gates
- Conditions and dependencies
- Parameters and variables
- Environment configurations

**GitHub Actions Workflows** (`gha-pipeline-visualization.html`) supports:
**Azure DevOps:**
- 🔐 Authentication steps
- 🧹 Cleanup operations
- ✅ Validation tasks
- ↩️ Rollback/undo operations
- 📦 Artifact operations
- 📤 Publishing steps
- ⬇️ Download operations
- 🚀 Deployment/migration steps
- 📊 Reporting and checks
- 📥 Installation tasks
- ⏸️ Manual approval gates

**GitHub Actions:**
- 📥 Checkout actions
- ⚙️ Setup actions (Node, Python, etc.)
- 📤 Upload artifacts
- ⬇️ Download artifacts
- 💾 Cache operations
- 🚀 Deploy actions
- 🧪 Test execution
- 🔨 Build steps
- 🔍 Linting and code qualityline YAML files with:
- Stages, jobs, and steps
- Script tasks and built-in tasks
- PowerShell and Bash scripts
- Manual validation/approval gates
- Conditions and dependencies
- Parameters and variables
- Environment configurations

## 🎨 Example Pipeline Elements Detected

- 🔐 Authentication steps
- 🧹 Cleanup operations
- ✅ Validation tasks
- ↩️ Rollback/undo operations
- 📦 Artifact operations
- 📤 Publishing steps
- ⬇️ Download operations
- 🚀 Deployment/migration steps
- 📊 Reporting and checks
- 📥 Installation tasks
- ⏸️ Manual approval gates

## 🔒 Privacy & Security

- **100% Client-Side** - All processing happens in your browser
- **No Data Transmission** - Your YAML files are never uploaded anywhere
- **No Tracking** - No analytics or telemetry
- **No Backend** - No servers, APIs, or external services
- **Offline Capable** - Works without internet (after initial CDN load)

## 📝 License

This tool is **free and open for use** without restrictions. 
/jobs are properly sequenced
- Approval gates are in the right places (Azure DevOps)
- Job dependencies are correctly configured (GitHub Actions)
- Dependencies are correctly configured

### 2. Documentation
Generate visual documentation by:
- Loading your pipeline/workflow file
- Taking screenshots of the visualization
- Including in your project documentation

### 3. Training & Onboarding
Help new team members understand your CI/CD process:
- Show the complete pipeline/workflow flow
- Click through steps to explain each operation
- Use as a teaching tool for Azure DevOps or GitHub Actions

### 4. Debugging
When pipelines/workflows fail, use the visualizer to:
- Understand the execution flow
- Identify which steps have conditions
- Review environment variables and configurations

### 5. Migration Planning
Use both visualizers to:
- Compare Azure DevOps and GitHub Actions implementations
- Plan migrations between platforms
- Understand structural differencenization
- Add comments to your YAML - they'll appear in the raw data view

### Troubleshooting
- **File won't load?** Check that it's a valid YAML file
- **Missing details?** Press F12 and check the Console for errors
- **Rendering issues?** Try refreshing the page and reloading the file
- **Can't see diagrams?** Ensure JavaScript is enabled in your browser

## 🎯 Common Use Cases

### 1. Pipeline Review
Before deploying to production, visualize your pipeline to verify:
- All stages are properly sequenced
- Approval gates are in the right places
- Dependencies are correctly configured

### 2. Documentation
Generate visual documentation by:
- Loading your pipeline file
- Taking screenshots of the visualization
- Including in your project documentation

### 3. Training & Onboarding
Help new team members understand your CI/CD process:
- Show the complete pipeline flow
- Click through steps to explain each operation
- Use as a teaching tool for Azure DevOps

### 4. Debugging
When pipelines fail, use the visualizer to:
- Understand the execution flow
- Identify which steps have conditions
- Review environment variables and configurations

## 📞 Support

For issues or questions:
- Open an issue in the GitHub repository
- Review existing issues for solutions
- Check the browser console (F12) for error messages

## 🎉 Acknowledgments

- Built with modern web technologies
- Inspired by the need for better pipeline visibility
- Designed for DevOps teams and developers
- **Created with AI assistance** - This tool and documentation were developed using GitHub Copilot AI

---

**Made with ❤️ for the DevOps community**

*Start visualizing your pipelines today - no setup required!*