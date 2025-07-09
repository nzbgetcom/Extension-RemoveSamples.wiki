# RemoveSamples-NZBGet Wiki

Welcome to the comprehensive documentation for RemoveSamples-NZBGet, a modern NZBGet extension for intelligent sample file detection and removal.

## 🎯 Overview

RemoveSamples is a next-generation NZBGet extension that automatically detects and removes sample files and directories before your media managers (Sonarr/Radarr/Lidarr/Prowlarr) process the downloads. Built with modern development practices, it replaces older solutions with advanced detection algorithms and user-friendly configuration.

## 📖 Complete Documentation

### 🚀 Getting Started
1. **[Installation Guide](02_Installation_Guide)** - Step-by-step installation for all platforms (Docker, Unraid, Linux, Windows, macOS)
2. **[Configuration Reference](03_Configuration_Reference)** - Complete settings documentation with examples and best practices
3. **[Testing Guide](04_Testing_Guide)** - Comprehensive testing procedures to verify functionality across different platforms
4. **[Workflow Integration](05_Workflow_Integration)** - Integration with Sonarr/Radarr/Lidarr and optimal script ordering

### 🔍 Understanding RemoveSamples
5. **[Detection Logic](06_Detection_Logic)** - Technical details of how sample detection algorithms work
6. **[Comparison with DeleteSamples](09_Comparison_DeleteSamples)** - Why RemoveSamples is superior to the legacy DeleteSamples.py script

### 🛠️ Troubleshooting & Support
7. **[Troubleshooting Guide](07_Troubleshooting_Guide)** - Solutions to common issues across all platforms and environments
8. **[FAQ](08_FAQ)** - Frequently asked questions with detailed answers

### 🤝 Community & Development
9. **[Contributing](10_Contributing)** - Development guidelines, testing procedures, and how to contribute to the project

## ✨ Key Features

### Smart Detection
- **Pattern-based identification** - Multiple filename patterns for comprehensive detection
- **Size-based filtering** - Configurable thresholds for video and audio files
- **Directory cleanup** - Removes entire sample directories

### Modern Interface
- **Dropdown configuration** - No more editing configuration files
- **Real-time feedback** - Clear status messages and logging
- **Professional integration** - Seamless NZBGet experience

### Robust & Reliable
- **Comprehensive testing** - Full test coverage with automated CI/CD
- **Error handling** - Graceful handling of edge cases
- **Performance optimized** - Minimal impact on your system

## 🆚 Why Choose RemoveSamples?

### vs DeleteSamples.py (Legacy Script)
| Feature | DeleteSamples.py | RemoveSamples |
|---------|-----------------|---------------|
| **Configuration** | Manual file editing | Modern dropdown interface |
| **Directory Removal** | ❌ No | ✅ Yes |
| **Extension Format** | ❌ Legacy script | ✅ Modern NZBGet extension |
| **Pattern Detection** | ❌ Basic | ✅ Advanced multi-pattern |
| **Audio Support** | ❌ Limited | ✅ Full configurable support |
| **Testing** | ❌ None | ✅ Comprehensive test suite |
| **Maintenance** | ❌ Abandoned | ✅ Active development |

**[See detailed comparison →](09_Comparison_DeleteSamples)**

## 🔧 Quick Configuration

```
Extension Settings → RemoveSamples
├── Remove Directories: Yes
├── Remove Files: Yes  
├── Debug: No
├── Video Size Threshold: 150 MB
└── Audio Size Threshold: 2 MB
```

## 📊 Sample Detection Examples

### ✅ Will Be Removed
- `Movie.Name.2023.sample.mkv`
- `sample.mp4` 
- `preview_sample.avi`
- `samples/` directory
- Video files under size threshold

### ❌ Will Be Preserved  
- `Movie.Name.2023.1080p.mkv` (normal size)
- `soundtrack.mp3` (no sample pattern)
- `behind-the-scenes.mp4` (above threshold)

## 🧪 Testing Your Installation

RemoveSamples includes comprehensive testing procedures for all platforms:

### Platform-Specific Testing
- **[Linux Testing](04_Testing_Guide#-linux-testing)** - Ubuntu, Debian, CentOS, RHEL
- **[Docker Testing](04_Testing_Guide#-docker-testing)** - LinuxServer, Official containers
- **[Unraid Testing](04_Testing_Guide#-unraid-testing)** - Complete Unraid procedures
- **[Windows Testing](04_Testing_Guide#-windows-testing)** - Native and PowerShell
- **[macOS Testing](04_Testing_Guide#-macos-testing)** - Homebrew and manual installations

### Quick Test Command
```bash
# Create test files and verify RemoveSamples works
cd /tmp && mkdir test && cd test
echo "content" > movie.sample.mkv && echo "content" > movie.1080p.mkv
# Run RemoveSamples test - see Testing Guide for complete procedure
```

**[Complete Testing Guide →](04_Testing_Guide)**

## 🛡️ Security & Quality

RemoveSamples is built with enterprise-grade practices:
- **Automated security scanning** with CodeQL
- **Dependency vulnerability monitoring** with Dependabot  
- **Comprehensive test coverage** with automated CI/CD
- **Professional code review** workflow

## 🏆 Official Recognition

**🎉 RemoveSamples has been officially adopted by the NZBGet team!**

The extension is now available through the official NZBGet Extension Manager, making installation as simple as:
1. **Settings → Extension Manager**
2. **Find "RemoveSamples"**
3. **Click Install**

## 📞 Support

- **🐛 Bug Reports:** [GitHub Issues](https://github.com/Anunnaki-Astronaut/RemoveSamples-NZBGet/issues)
- **💬 Discussions:** [GitHub Discussions](https://github.com/Anunnaki-Astronaut/RemoveSamples-NZBGet/discussions)
- **🔒 Security Issues:** anunnaki.astronaut@machinamindmeld.com
- **📖 Documentation:** You're here!

## 📋 Documentation Navigation

**New to RemoveSamples?** Start here:
1. **[Installation Guide](02_Installation_Guide)** → Set up the extension
2. **[Configuration Reference](03_Configuration_Reference)** → Configure settings
3. **[Testing Guide](04_Testing_Guide)** → Verify it works
4. **[Workflow Integration](05_Workflow_Integration)** → Integrate with your setup

**Having issues?**
- **[Troubleshooting Guide](07_Troubleshooting_Guide)** → Solve common problems
- **[FAQ](08-FAQ)** → Quick answers to frequent questions

**Want to contribute?**
- **[Contributing](10_Contributing)** → Development guidelines and how to help

**Technical details:**
- **[Detection Logic](06_Detection-Logic)** → How the algorithms work
- **[Comparison with DeleteSamples](09_Comparison_DeleteSamples)** → Technical comparison with legacy solutions

---

**Ready to get started?** → **[Installation Guide](02_Installation_Guide)**  
**Questions?** → **[FAQ](08-FAQ)** | **[GitHub Discussions](https://github.com/Anunnaki-Astronaut/RemoveSamples-NZBGet/discussions)**