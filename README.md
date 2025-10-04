# Homebrew Tap for Leizi Shell

Official Homebrew tap for [Leizi Shell](https://github.com/Zixiao-System/leizi-shell) - A modern POSIX-compatible shell with beautiful prompts and powerful features.

## Installation

### Quick Install (Recommended)

```bash
brew install Zixiao-System/leizi/leizi
```

### Alternative: Add Tap First

```bash
# Add the tap
brew tap Zixiao-System/leizi

# Install leizi
brew install leizi
```

## Post-Installation Setup

After installation, you can optionally:

### Add Leizi to System Shells
```bash
/opt/homebrew/opt/leizi/post_install.sh
```

### Set as Default Shell
```bash
chsh -s /opt/homebrew/bin/leizi
```

## Features

Leizi Shell includes:

- 🎨 **Beautiful Prompts** - Powerlevel10k-inspired design
- 🔍 **Git Integration** - Real-time status in prompt
- 📋 **ZSH-Style Arrays** - Advanced array support
- ⚡ **Smart Completion** - Intelligent tab completion
- 🌈 **Syntax Highlighting** - Fish Shell style highlighting
- ⚙️ **Job Control** - Background jobs, fg, bg support
- 🔄 **Pipes & Redirection** - Full I/O redirection support
- 📦 **Configuration System** - INI-style config files

## Configuration

Configuration file location: `~/.config/leizi/config`

## Resources

- **Project Homepage**: https://github.com/Zixiao-System/leizi-shell
- **Documentation**: https://github.com/Zixiao-System/leizi-shell/tree/main/docs
- **Report Issues**: https://github.com/Zixiao-System/leizi-shell/issues

## Version History

- **v1.4.0** (2025-10-04) - Package Management & Distribution
- **v1.3.0** (2025-10-03) - Syntax Highlighting & Performance
- **v1.2.0** - Modularization & Testing
- **v1.1.1** - Job Control System
- **v1.1.0** - Pipes & I/O Redirection
- **v1.0.0** - Initial Release

## License

GPL-3.0 - See [LICENSE](https://github.com/Zixiao-System/leizi-shell/blob/main/LICENSE)
