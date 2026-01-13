# Pipeline Visualizer

A lightweight, standalone HTML tool for visualizing CI/CD pipeline YAML files. No installation, no dependencies, no backend required - just open and use!

## 🎯 What is This?

This is a single-file HTML application that provides an **easy-to-use visual representation of CI/CD pipelines**. It automatically detects whether your YAML file is an Azure DevOps Pipeline or GitHub Actions Workflow, then parses it and generates an interactive diagram showing stages/jobs, steps, dependencies, and approval gates - all running entirely in your browser.

### ✨ Auto-Detection

The visualizer automatically detects which platform your YAML file is for:
- **Azure DevOps Pipelines** - Detects `stages:`, `pool:`, `trigger:`, and ADO-specific syntax
- **GitHub Actions Workflows** - Detects `on:`, `runs-on:`, `uses:`, and GHA-specific syntax

Just drop in any pipeline YAML file and it handles the rest!

Perfect for:
- 📊 Understanding complex pipeline structures
- 🔍 Reviewing pipeline configurations before deployment
- 📚 Documentation and presentations
- 🎓 Learning CI/CD pipeline architecture
- 👥 Team collaboration and code reviews
- 🔄 Comparing pipelines across platforms

## ✨ Features

- **🤖 Auto-Detection** - Automatically identifies Azure DevOps or GitHub Actions pipelines
- **📁 Universal Support** - Works with both Azure DevOps Pipelines and GitHub Actions Workflows
- **🎨 Interactive Diagrams** - Visual flowcharts with Mermaid.js
- **🔍 Detailed Step View** - Click any step to see its code, inputs, and configuration
- **📊 Comprehensive Display** - Shows stages, jobs, steps, dependencies, and approval gates
- **⚡ Fast & Lightweight** - Runs entirely client-side with no server required
- **🔒 Secure** - Your pipeline files never leave your machine
- **🎭 Smart Detection** - Automatically identifies step types with platform-specific icons
- **🎨 Platform Theming** - Azure (blue/purple) and GitHub (blue) themed UI
- **🎭 Smart Detection** - Automatically identifies step types with icons
- **📋 Full Context** - View scripts, environment variables, conditions, and all configuration

## 🚀 How to Use
1. **Download** the `pipeline-visualization.html` file
2. **Open** it in your web browser (Chrome, Edge, Firefox, Safari)
3. **Click** the "Choose Pipeline YAML File" button
4. **Select** any Azure DevOps Pipeline or GitHub Actions Workflow YAML file
5. **Watch** as it auto-detects the platform and displays your pipeline!
6. **Explore** the interactive visualization with platform-specific theming
3. **Click** the "Choose YAML File" button
4. **Select** your GitHub Actions workflow YAML file (typically from `.github/workflows/`)
5. **Explore** the interactive visualization!

### Using the Visu/jobs** displayed in colored sections
- Each stage/job shows its **steps**
- **Dependencies** between stages and jobs are clearly marked
- **Manual approval gates** are highlighted with timeout information (Azure DevOps)
- **Job dependencializer

#### View Pipeline Structure
- See all **stages/jobs** displayed in colored sections
- Each stage/job shows its **steps** with smart icons
- **Dependencies** between stages and jobs are clearly marked
- **Platform-specific features** highlighted:
  - Azure DevOps: Manual approval gates with timeout information
  - GitHub Actions: Job dependencies with `needs:` relationships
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
- Mermaid.js for diagram rendering
- js-yaml for YAML parsing
- Platform auto-detection engine
- Dynamic theming system

### Platform Support

**Azure DevOps Pipelines** - Automatically detects and renders:
- Stages, jobs, and steps
- Script tasks and built-in tasks
- PowerShell and Bash scripts- Automatically detects and render
### Smart Icon Detection

The visualizer automatically assigns contextual icons based on step content:

**Azure DevOps Steps:**
- 🔐 Authentication and security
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

**GitHub Actions Steps:**
- 📥 Checkout actions
- ⚙️ Setup actions (Node, Python, etc.)
- 📤 Upload artifacts
- ⬇️ Download artifacts
- 💾 Cache operations
- 🚀 Deploy actions
- 🧪 Test execution
- 🔨 Build steps
- 🔍 Linting and code quality

## 💡 Common Use Cases

- **Pipeline Development** - Visualize and understand your pipeline before committing
- **Code Reviews** - Share visual representations of pipeline changes with auto-detected platform
- **Documentation** - Generate diagrams for wikis and documentation (works with both platforms)
- **Troubleshooting** - Understand the flow and identify issues in any pipeline format
- **Learning** - Great for understanding how CI/CD pipelines work across platforms
- **Migration Planning** - Compare Azure DevOps and GitHub Actions pipelines side-by-side
- **Multi-Platform Teams** - Single tool for teams using both Azure DevOps and GitHub

## 🔒 Privacy & Security

- **100% Client-Side** - All processing happens in your browser
- **No Data Transmission** - Your YAML files are never uploaded anywhere
- **No Tracking** - No analytics or telemetry
- **No Backend** - No servers, APIs, or external services
- **Offline Capable** - Works without internet (after initial CDN load)

## 📝 License

This tool is **free and open for use** without restrictions.

## 🤝 Contributing

Feel free to fork, modify, and improve this tool. Share your enhancements with the community!

## 💬 Feedback

Have suggestions or found a bug? Open an issue or submit a pull request.
- Compare Azure DevOps and GitHub Actions implementations
- Plan migrations between platforms
- Understand structural differencenization
- Add comments to your YAML - they'll appear in the raw data view

### Troubleshooting
- **File won't load?** Check that it's a valid YAML file
- **Missing details?** Press F12 and check the Console for errors
- **Rendering issues?** Try refreshing the page and reloading the file
- **Can't see diagrams?** Ensure JavaScript is enabled in your browser

## 📞 Support

For issues or questions:
- Open an issue in the GitHub repository
- Review existing issues for solutions
- Check the browser console (F12) for error messages

## 🎉 Acknowledgments

- Built with modern web technologies
- Supports both Azure DevOps and GitHub Actions
- Inspired by the need for better pipeline visibility across platforms
- Designed for DevOps teams and developers
- **Created with AI assistance** - This tool and documentation were developed using GitHub Copilot AI

---

**Made with ❤️ for the DevOps community**

*Start visualizing your pipelines today - no setup required, works with both Azure DevOps and GitHub Actions!*