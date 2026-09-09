PathfinderJson Skill Lists
==========================
 
Skill Lists is a new feature originally built for PathfinderJson 1.3, but was backported to version 1.2.2 and 1.2.3.
 
Skill Lists was originally created for a different system called Sentinels, where the skills a character has can vary (from game to game, but also character to character), but was also added to PathfinderJson as it has a use within Pathfinder as well. Primarily, it allows support for the Psionics Unleashed third-party ruleset, which adds 2 skills that isn't otherwise present in Pathfinder. If there are other situations where characters could have other skills not included in Pathfinder, they could also be added in via a skill list file - for PathfinderJson 1.2.2, this can also be used to redefine which ability modifier to use with a particular skill.

The Skill List is set on a per-sheet basis, with all new sheets defaulting to just using the standard Pathfinder skill list. If you wish to change a sheet's skill list, you can do so via the Sheet Settings dialog in PathfinderJson 1.2.3 and 1.3. PathfinderJson 1.2.2 also supports this feature, but lacks the Sheet Settings dialog to change it easily (instead, it can be changed via the Raw JSON view).

Note that version 1.1 and prior will actually delete and reset this setting, if you open your sheet file in one of those earlier versions (as will Mottokrosh's site if you upload and download a sheet through that). Versions 1.1.1 through 1.2.1 will not delete this setting, but also will not read it, and will instead always load the standard list.
 
Here, I'll describe how to change it, and then also describe how to get set up creating your own skill list as needed.
 
## Changing a Sheet's Skill List ##

To set or change a sheet's Skill List in PathfinderJson 1.2.3 or 1.3, you'll want to do the following:

1. open the sheet you want to change the skill list for
2. open File > Sheet Settings…
3. In the "Skill List" setting, select the skill list you want to use. You can either use the Standard list or the Psionics list (which is the same as the standard but adds on the two Psionics skills), or you can select a custom skill list file that you've created or downloaded.
4. Once you've made a selection, click "OK" and then save the file (via File > Save, or selecting the Save button from the toolbar)

This feature is displayed in the raw JSON file/view under the "sheetSettings" object: there, it's called "skillList". While you can edit this setting via the raw JSON view, it's more recommended to use the dialog (although in version 1.2.2 and earlier, this can only be edited via the raw JSON view).

## Creating Your Own Skill List File ##

For characters or games where you want to add on custom skills beyond what's present in Pathfinder and/or Psionics Unleashed, you have the ability to create your own skill list file.

Each skill list file is a JSON file that lists all the different skills a character can have, as well as details like which ability modifier is applied to that skill and if it can support specializations (such as the Craft and Perform skills in standard Pathfinder).

To create a file, it's highly recommended you start with the Standard skill list file built into PathfinderJson as a basis. With that file as a jumping off point, you can add on more skills or delete which ones are not needed. You can download a copy of the file directly from this source code repository: [pathfinder.json](https://github.com/JaykeBird/PathfinderJson/blob/master/PathfinderJson/SkillList/pathfinder.json).

With the file open, you can download it by selecting the Download button on the bar immediately above the top of the file (on the right side of the bar, near the text that says "Raw"). And then after it's downloaded, you can open it up in a text editor - Notepad will work just fine, but code editing tools like Visual Studio Code may help a little bit to make sure you don't make any major mistakes.

With the file open in a text editor, let's go over what's all in the file, before we discuss editing the file directly.

### Elements of the Skill List File ###

So you should start with seeing 4 lines at the top; we won't want to delete these. 

```
    {
      "name": "Pathfinder",
      "system": "Pathfinder1e",
    "skills":[
```

The first line is just a curly bracket and nothing else, that can stay there. The second line starts with "name" and then after the colon, defines a name "Pathfinder". If you wish, you can change the name to something else, but make sure you include quotes and don't forget the comma at the end. The third line starts with "system", and defines which TTRPG system this file is for. This can stay unchanged. The fourth line starts with "skills", and should also stay unchanged.

(Also, at the very bottom of the file, there's a final last line that includes two closing brackets. These should also remain untouched. Make sure to not include anything else beyond this last line.)

After this, now we start with a big list of all the skills. Each skill is listed on its own line, and includes a comma at the end of each line (except the very last one that *doesn't* end with a comma). If you skim through each line one by one, you can start to perhaps grasp what all is being listed here.

For each line that defines a skill, it has a list of data going from left to right. Going in order, we have "name" (the skill's name used by PathfinderJson itself), "displayName" (the name to show in PathfinderJson's UI), "modifier" (the ability modifier that is associated with that skill), "hasSpecialization" (which defines skills with specializations, like Craft), and "infoUrl" (which is the address of a webpage that displays more info on that skill).

Let's explore two examples, the Climb and Craft1 skills.

```json
    {"name": "climb", "modifier": "STR", "infoUrl": "https://d20pfsrd.com/skills/climb"},
```

So, let's start with the easier example first, Climb. We start at the left, and going to the right. First, we encounter the curly bracket, let's skip over that. Then we encounter "name", for which we fill in the skill's name: Climb. Make sure the first letter is lowercase, so "climb" rather than "Climb". We don't encounter a "displayName" here, which is fine, PathfinderJson will just use whatever's listed under "name". Next, we find "modifier", and we've put in "STR" - short for "strength". The Climb skill uses the Strength ability, and other skills will use other abilities, so you'll see "INT" or "WIS" or "CHA" listed in others. We don't encounter a "hasSpecialization", which again is fine, as the Climb skill doesn't have specializations in standard Pathfinder. Finally, we have "infoUrl", which points to a webpage at d20pfsrd.com where you can find more info on this Climb skill. We then end off the line with the other curly bracket and a comma. That's it!

If you want to add your own skills and it's just a single word like "Climb" or "Linguistics", then you can copy and paste this entire line, change out the name and modifier as needed, and there you go! 

For more advanced scenarios, let's look at the second example: Craft1.

```json
    {"name": "craft1", "displayName": "Craft", "modifier": "INT", "hasSpecialization": true, "infoUrl": "https://d20pfsrd.com/skills/craft"},
```

With Craft1, we can see there's a bit more going on here. Let's go again from left to right. We start again with a curly bracket, and then we find "name" again. Here, the name is "craft1"; of course, we don't want "Craft1" to appear in the UI (that feels a bit robotic), so after that we find "displayName". Here, we just put in "Craft" (make sure this is capitalized), which PathfinderJson will use to display; rather than showing "Craft1", it'll just say "Craft". Moving on, we next find "modifier"; for the Craft skill, Intelligence is the relevant modifier, so we put "INT" in here. We next encounter "hasSpecialization", which has the word "true" written after it *without quotes*; this tells PathfinderJson that this skill uses specializations, which it does - this appears in the UI as a pencil icon that users can click on. Next, we have the "infoUrl" section, and the address to a webpage with more info on the Craft skill. Finally, we end off with the other curly bracket and the comma.

As a refresher and more easy way to organize this, let's display this as a table.

Element Name | What this is | Examples
------|----------------------|----------------------------
name | the name of the skill (make sure the first letter is lowercase) | "climb", "linguistics", "senseMotive", etc.
displayName | the name to show in PathfinderJson's UI, if you want it different from the name above (here, capitalize the parts you want capitalized) | "Craft", "Knowledge (local)", "Sense Motive", etc.
modifier | the ability modifier to use with this skill | "INT", "WIS", "CHA", "STR", "DEX", "CON"
hasSpecialization | set if this skill uses specializations; don't add this in otherwise | true (*no quotes*)
infoUrl | the webpage that lists more info on this skill (if you don't have a specific webpage, then just enter in two quotes with nothing in the middle: `""`) | "https://d20pfsrd.com/skills/craft", etc.
