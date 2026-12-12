# Manual checks

Use a [local installation](QUICKSTART.md) and a test profile with a fictional Discord handle.

| Step | Expected result |
| --- | --- |
| Open the directory on a new database. | The directory loads with no profiles. |
| Create a level 6 profile with the Support role. | A card appears with the submitted level and role. |
| Set the minimum level to 7, then reset it. | The card disappears, then returns. |
| Filter by Support and switch between English and Russian. | The labels change and the profile remains visible. |
| Open the directory in a private window. | The card is visible without the original browser's editing controls. |
| In the original window, change the level to 8 and reload. | The updated level persists. |
| Delete the test card from the original window. | The card disappears after reloading both windows. |

For a direct API check, see [the filtered player request](README.md#how-it-works).
