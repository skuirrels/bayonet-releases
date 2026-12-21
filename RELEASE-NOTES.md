Bayonet 0.1.50, built from f2c54a9.

- **C# live templates:** type an abbreviation such as `ctor`, `prop`, `foreach`, `try`, `using`, `cw` or `fact` and press Tab. There are 35, listed in Settings › Editor › Live Templates.
- **C# postfix templates:** type `.if`, `.var`, `.foreach`, `.nn`, `.await` and others after an expression and press Tab. They also work on awaited calls, comparisons such as `items.Count == 0.if`, and LINQ chains over several lines.
- **Postfix completion in every language:** expressions over several lines keep their indentation, and Tab expands a postfix key typed in full instead of inserting a loosely matching member.

macOS builds are not notarised yet: the first time, right-click Bayonet in Applications and choose **Open**.

- `Bayonet-Windows-Setup.exe`: Windows installer (version 0.1.43)
- `Bayonet-Windows.msi`: Windows MSI package (version 0.1.43)
- `Bayonet-macOS-AppleSilicon.dmg`: Apple Silicon
- `Bayonet-macOS-Intel.dmg`: Intel
- `Bayonet-Linux-amd64.deb`: Debian / Ubuntu (version 0.1.43)
- `Bayonet-Linux-x86_64.rpm`: Fedora / RHEL / openSUSE (version 0.1.43)

Installed copies update themselves: Bayonet checks for a newer version when it starts, and Help ▸ Check for Updates checks on demand. Download page: https://skuirrels.github.io/bayonet-releases/
