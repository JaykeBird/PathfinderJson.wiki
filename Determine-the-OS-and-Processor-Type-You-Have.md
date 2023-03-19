PathfinderJson is available in various different releases: the x64 release, the x86 release, and (starting with version 1.2.3) the Arm64 release. You'll want to select the release that is best suited for your computer's processor type, but if you're unsure what that is, this is where this guide will help!

## First Off

1. Most people nowadays have a 64-bit computer, so the x64 version is the way to go if you just want to jump in. If there's an issue or it doesn't run, then you can come back and go through the guide in proper.
2. If you already have PathfinderJson on your computer, it can easy tell you what version you have. Just open up PathfinderJson, go to "Help > About > Platform Info" and look at the OS Architecture line. That'll tell you which one you should be going for.
3. You can try using the [WhatsMyOs.com website](https://whatsmyos.com/) to get an idea, but it isn't always 100% sure. If that leads you astray as well, then let's continue with the below.
4. Finally, this guide is just for Windows, which is what all existing versions of PathfinderJson are designed to work for. If you're on a Mac, you're 99% likely running a 64-bit processor of some type (either x64 or Arm64). If you're on Linux, I assume you know how to find this info yourself already.

## Step 1: Opening the system settings page

So we'll want to look at your System About page to get the info we're looking for.

### Quick way (Windows 10/11)

If you're on Windows 10 or Windows 11, you can press the "Windows" and "R" keys together to open the Run dialog. In there, type "`ms-settings:about`" (without the quotes) and hit Enter. Ideally, you should then see the Settings app appear; if it does, continue to step 2. If you get an error message in response, then let's try the other slower way.

### Slower way

(If you're not running an English version of Windows, you'll need to translate the text that I'll ask you to type in.)

To get started, you'll want to open the Control Panel. The quickest way is to use the search box on your taskbar or Start menu, and type in "Control Panel". Once you've opened the Control Panel, go to the search field in the top-right of the window and type "System". You may see a number of search results come up, but you'll want to specifically click on the actual word "System", which should be at the top of the results.

From there, you'll be brought to a window that'll give us the info we're looking for! Now you can continue to step 2.

## Step 2: Processor type

You may have to scroll, but look for the line that says "System type". This will tell you the type of processor you have, and some other info. (If you're not using an English version of Windows, the words in quotes will probably be translated to your language on the settings page in question.)

- If the line starts with "`32-bit operating system`", then it doesn't matter what the rest of it says. You're running Windows as 32-bit, and you'll want to use the x86 version of PathfinderJson (or other programs).
- If the line starts with "`64-bit operating system`", then you're running Windows as 64-bit and you're good to use the x64 version of PathfinderJson.
    - If the line also says "`ARM-based processor`", then you're good to use either the Arm64 version or x64 versions of PathfinderJson.
- If the line says something else... then you have an interesting computer setup! You'll want to consult the Internet about that line.

## Step 3 (optional): What OS do you have

In case you're not super sure what OS you have, you can also see it on this very same page! You'll want to look for a section that says "Windows specifications" or "Windows edition" (again, this may differ on non-English versions of Windows). In that section, it'll tell you if you have Windows 7, Windows 10, Windows 11, or Windows... something else.

For PathfinderJson, as long as you're running Windows 7 or a higher number, then you should be able to run it just fine. (Note that you Windows 7 users will need to make sure you have the latest updates installed.)