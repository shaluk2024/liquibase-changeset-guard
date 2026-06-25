# Liquibase Changeset Guard

⚠️ **Status: In Testing** - This plugin is currently under development and testing. Public release is pending.

An IntelliJ IDEA plugin that detects and prevents modifications to committed Liquibase changesets, ensuring database migration integrity and preventing common mistakes in Liquibase-based projects.

## Overview

Liquibase Changeset Guard is a powerful IntelliJ IDE plugin designed to protect your database migrations by highlighting and warning against modifications to changesets that have already been committed to version control. This helps teams maintain the immutability principle of Liquibase changesets and prevents accidental corruption of migration history.

## Features

✨ **Real-time Detection** - Instantly identifies modifications to committed Liquibase changesets as you edit  
🎨 **Visual Highlighting** - Highlights problematic changes with clear, visible warnings  
📋 **Git Integration** - Leverages Git history to determine which changesets have been committed  
⚡ **Performance Optimized** - Lightweight analysis that doesn't impact IDE performance  
🔍 **Comprehensive Coverage** - Detects changes across all Liquibase changeset types  
🎯 **Smart Warnings** - Distinguishes between committed and uncommitted changesets

## Installation

### For Testing (Development Build)

Since the plugin is currently in testing, follow these steps to install the development build:

1. Clone the repository:
   ```bash
   git clone https://github.com/shaluk2024/liquibase-changeset-guard.git
   cd liquibase-changeset-guard
   ```

2. Build the plugin:
   ```bash
   ./gradlew build
   ```

3. The built plugin JAR will be available at `build/distributions/`

4. Install in IntelliJ IDEA:
  - Go to **Settings** → **Plugins** → **⚙️** → **Install Plugin from Disk**
  - Select the JAR file from `build/distributions/`
  - Restart IntelliJ IDEA

### From JetBrains Marketplace (Coming Soon)

Once testing is complete and the plugin is published, installation will be available directly from the JetBrains Marketplace.

## Requirements

- IntelliJ IDEA 2021.1 or later (Community or Ultimate Edition)
- Java 11 or later
- Git integration enabled in your IntelliJ project
- Liquibase changesets in your project (XML, YAML, or JSON format)

## Usage

### How It Works

Once installed, the plugin automatically:

1. **Monitors your Liquibase files** - Scans all Liquibase changelog files (`*.xml`, `*.yaml`, `*.json`)
2. **Checks Git history** - Uses Git's change history to identify which changesets have been committed
3. **Highlights violations** - Marks any modifications to committed changesets with visual warnings
4. **Provides context** - Shows information about the changeset and the violation

### Visual Indicators

- **Red wavy underline** - Indicates a modification to a committed changeset
- **Inspection warning** - Displays in the Inspections panel with detailed information
- **Hover tooltip** - Shows the changeset ID and reason for the warning

### Example Scenario

```xml
<!-- Committed changeset - SHOULD NOT BE MODIFIED -->
<changeSet id="1" author="john.doe">
    <createTable tableName="users">
        <column name="id" type="int" autoIncrement="true">
            <constraints primaryKey="true"/>
        </column>
    </createTable>
</changeSet>

<!-- New changeset - OK to modify -->
<changeSet id="2" author="jane.smith">
    <addColumn tableName="users">
        <column name="email" type="varchar(255)"/>
    </addColumn>
</changeSet>
```

If you modify the committed changeset (id="1"), the plugin will highlight it and warn you not to modify committed changesets.

## Configuration

### Plugin Settings

You can configure the plugin behavior through:

**Settings** → **Tools** → **Liquibase Changeset Guard**

#### Available Options

- **Enable/Disable** - Toggle the plugin on or off
- **Severity Level** - Choose between `Warning` or `Error` severity
- **Excluded Directories** - Specify paths to exclude from scanning (e.g., test directories)
- **Auto-fix on commit** - Automatically revert uncommitted changes when committing

## Troubleshooting

### Testing & Feedback

Since this plugin is in active testing, your feedback is crucial! If you encounter any issues:

1. **Report bugs** on [GitHub Issues](https://github.com/shaluk2024/liquibase-changeset-guard/issues)
2. **Include details:**
  - IntelliJ IDEA version
  - Plugin version
  - Steps to reproduce the issue
  - Liquibase file format (XML/YAML/JSON)
  - Error logs from the IDE

3. **Test checklist:**
  - [ ] Plugin installs without errors
  - [ ] Real-time detection works on XML/YAML/JSON files
  - [ ] Visual highlighting appears correctly
  - [ ] No IDE crashes or performance issues
  - [ ] Works with existing Liquibase projects

### Plugin Not Detecting Changesets

- Ensure your Liquibase files follow the correct naming convention
- Verify Git is initialized in your project root
- Check that the IDE has indexed your files (File → Invalidate Caches)

### Warnings Not Appearing

- Enable the inspection in **Settings** → **Editor** → **Inspections** → **Liquibase**
- Restart the IDE to refresh the analysis
- Ensure your changeset IDs are unique

### Performance Issues

- Disable scanning for large projects with thousands of changesets
- Exclude unnecessary directories from plugin configuration
- Update to the latest plugin version for performance improvements

## How It Works (Technical Details)

The plugin uses IntelliJ's inspection framework with two key components:

1. **HighlightVisitor** - Traverses the PSI (Program Structure Interface) tree of Liquibase files to identify changesets and their content
2. **ChangeListManager** - Integrates with Git to check if a changeset has been committed
3. **Semantic Analysis** - Compares the current changeset with its committed version to detect modifications

## Best Practices

✅ **DO:**
- Create new changesets for any database changes
- Review warnings before committing
- Use meaningful changeset IDs
- Document changeset purposes in comments

❌ **DON'T:**
- Modify committed changesets (use this plugin to prevent it!)
- Use identical changeset IDs
- Leave changesets in draft state indefinitely
- Merge conflicting changesets without review

## Contributing

Contributions are welcome! To contribute:

1. Fork the [repository](https://github.com/shaluk2024/liquibase-changeset-guard)
2. Create a feature branch (`git checkout -b feature/awesome-feature`)
3. Commit your changes (`git commit -m 'Add awesome feature'`)
4. Push to the branch (`git push origin feature/awesome-feature`)
5. Open a Pull Request

### Development Setup

```bash
# Clone the repository
git clone https://github.com/shaluk2024/liquibase-changeset-guard.git
cd liquibase-changeset-guard

# Build the plugin
./gradlew build

# Run tests
./gradlew test

# Run the plugin in a sandbox IDE
./gradlew runIde
```

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Support

- 📧 **Email** - For issues, email shalu.s2021@gmail.com
- 🐛 **Bug Reports** - Open an issue on [GitHub Issues](https://github.com/shaluk2024/liquibase-changeset-guard/issues)
- 💬 **Discussions** - Join community discussions on [GitHub Discussions](https://github.com/shaluk2024/liquibase-changeset-guard/discussions)

## Changelog

### Version 1.0.0 (In Development)
- Real-time changeset modification detection
- Git integration for commit history
- Support for XML, YAML, and JSON changeset formats
- Visual highlighting and inspection warnings
- **Status:** Currently in testing - feedback and bug reports welcome!

## Acknowledgments

Built with IntelliJ Platform SDK and inspired by best practices in Liquibase database migration management.

---

**Made with ❤️ for the Java and Liquibase community**