🚀 𝐏𝐚𝐠𝐞 𝐎𝐛𝐣𝐞𝐜𝐭 𝐌𝐨𝐝𝐞𝐥 (𝐏𝐎𝐌) – 𝐈𝐧𝐝𝐮𝐬𝐭𝐫𝐲-𝐋𝐞𝐯𝐞𝐥 𝐅𝐫𝐚𝐦𝐞𝐰𝐨𝐫𝐤

Automation Testing-Selenium Framework

📘 𝐅𝐨𝐥𝐝𝐞𝐫 & 𝐅𝐢𝐥𝐞 𝐁𝐫𝐞𝐚𝐤𝐝𝐨𝐰𝐧

1. 𝐛𝐚𝐬𝐞

- `BaseTest.java` → parent for all tests (setup/teardown, reporting, logging).
- `DriverFactory.java` → manages WebDriver (parallel runs, Selenium Grid).

2. 𝐩𝐚𝐠𝐞𝐬 (𝐂𝐨𝐫𝐞 𝐨𝐟 𝐏𝐎𝐌)

- Each page = one class (`LoginPage`, `HomePage`).
- Holds locators + actions.
 👉 Keeps tests clean, maintainable & reusable.

3. 𝐮𝐭𝐢𝐥𝐬

- `ConfigReader.java` → reads configs.
- `ExcelUtils.java` → data-driven testing.
- `TestUtils.java` → waits, screenshots, helpers.

4. 𝐟𝐚𝐜𝐭𝐨𝐫𝐲 → `BrowserFactory.java` → cross-browser/headless support.
5. 𝐜𝐨𝐧𝐬𝐭𝐚𝐧𝐭𝐬 → `FrameworkConstants.java` → central configs.
6. 𝐥𝐢𝐬𝐭𝐞𝐧𝐞𝐫𝐬 → `TestListener.java` → screenshots, logging, reporting.
7. 𝐫𝐞𝐬𝐨𝐮𝐫𝐜𝐞𝐬 → `config.properties`, `testdata.xlsx`.
8. 𝐭𝐞𝐬𝐭𝐬 → test classes (`LoginTest`, `ProductTest`) call page methods.
9. 𝐫𝐮𝐧𝐧𝐞𝐫𝐬 → `TestNGRunner.java` → suite execution & parallel runs.
10. 𝐫𝐞𝐩𝐨𝐫𝐭𝐬 → Extent/Allure → visual proof + screenshots.
11. 𝐥𝐨𝐠𝐬 → execution logs (Log4j/SLF4J) → debug CI/CD failures.

---

✅ 𝐖𝐡𝐲 𝐭𝐡𝐢𝐬 𝐰𝐨𝐫𝐤𝐬 𝐢𝐧 𝐢𝐧𝐝𝐮𝐬𝐭𝐫𝐲:

- Scalable → easy to add new pages/tests.
- Maintainable → UI changes only in `pages`.
- CI/CD Ready → works with Maven + Jenkins/GitLab.
- Transparent → logs & reports for debugging.

👉 Not just a folder structure — a blueprint for enterprise automation.

Grab your 𝐔𝐥𝐭𝐢𝐦𝐚𝐭𝐞 𝐐𝐀/𝐒𝐃𝐄𝐓 𝐊𝐢𝐭 Now!# -

<img width="466" height="666" alt="image" src="https://github.com/user-attachments/assets/83930869-35f4-4fad-aee1-a5b4254b1752" />
