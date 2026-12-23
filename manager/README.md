# NAJXBox Manager Creator 2.1.7

[Download Creator](NAJXBox_Manager_Creator_v2.1.7.exe) · [Release manifest](NAJXBox_Manager_Creator_2.1.7_RELEASE_MANIFEST.json) · [Update channel](../channel.json)

Released 2026-12-23. Public Manager has been retired. Existing Public installations require a manual switch to Creator. Existing Creator installations use **检查更新**.

- The XVM cell checks the installed WoT version against official release and build pages. A build-only result is marked 新构建. The check never downloads an XVM package.
- Aslain checks are retained. Active Box, MoE and Language tests are shown separately from formal availability.
- Language tests can start from a clean original client without a manual language backup. Keep the automatic recovery data until rollback completes.
- NA MoE threshold updates recognize the revised upstream page format.

All three Creator paths carry the same 586240 bytes. SHA256 `4d0bdf6df314ca176b94071bdd14a3f89a6307c7b17ebfa205a3cf4630624663`.

- `NAJXBox_Manager_Creator.exe` is the canonical updater path.
- `CNBOX_Manager_Creator.exe` is the compatibility alias.
- `NAJXBox_Manager_Creator_v2.1.7.exe` is the versioned release.

Creator is excluded from Gitee. The prior 2.1.6 files are archived. Roll back active language tests in Creator before reverting the application. Automated tests passed. Physical client rollback was not tested for this release.
