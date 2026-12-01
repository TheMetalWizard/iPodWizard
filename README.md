# iPodWizard
Originally created in 2004, iPW is an iPod firmware modification utility which allows you to customize the Stock OS of Clickwheel based iPods. From themes which modify the graphics to low level modifications of the firmware itself, it has long been an essential tool in the iPod modding scene.

# Paused 1st Dec 2026
I have paused work on iPodWizard for the time being. I'm very excited for the future slop we will witness when somebody picks up the baton. Since sarcasm doesn't translate, there it is.

I'm fed up with the current state of iPod CFW's and slop in the iPod and retro tech communities. It's no coincidence there's over 1,000x more activity in terms of new software in these communities.

I believed iPodWizard was different in some kind of way. It's not a CFW tool, it's a firmware editor. Its effects on the firmware comes down entirely to the user to research, learn, and modify at exclusively the user's abilities. Instead, we see single-purpose CFW's designed entirely from ripping off other peoples work, unnecessarily forking existing projects like RockBox, and the research of AI prompting with no actual effort from a developer. In my current AI disclosure statement, I wrote it in good faith that the program wouldn't be slop, that I have actually tested it, using modifications I have extensively tested both recently and years ago when I originally wrote the modifications. Functionally, iPodWizard remains the same program, while adding more information to make modifications easier to understand and create, while making the user experience at least slightly better. Now, it's lumped together as yet another AI slop piece, and I don't want to have anything to do with that pile.

CFW's have and always will be risky, and they are the latest trend in this community I used to call home. I have seen my own friends have their iPods completely bricked, losing hundreds of dollars of investment into technology that I have a true passion for. While iPodWizard is not a CFW, it falls into the same pile to uneducated users who want to straw man a comparison.

I've seen folks call me a hypocrite for calling CFW's slop when they brick an iPod, while also using AI to build iPodWizard. To stick to my word, beliefs, and real love towards this old MP3 player, I'm pausing the project.

## How to run iPodWizard
1. Download the program from the releases tab
2. Extract all files
3. PixoNames.txt & iPW.ini MUST be in the same folder as iPodWizard.exe
4. (Optional) Run the program as administrator (This is required to gain access to connected iPods)
5. Begin editing!

## Building from source
#### Requirements:
- Microsoft Visual Studio 2005 with MFC and Visual C++
- Static Unicode MFC Library (This is not included in VS2005 express)
- The entire source, including the ZipArchive project.

#### VS2005 IDE building:
1. Open './iPodWizard.sln'
2. Select 'Release' configuration (Win32)
3. Build the iPodWizard project
   - You can also build the whole Solution, although this is not needed since './Zip.lib' is prebuilt
4. The program will build into './Release/iPodWizard.exe'
5. Copy 'PixoNames.txt', 'iPW.ini', 'iPodWizard.exe' to a new folder to use.

#### (Optional) Rebuilding Zip.lib
1. Open './zip/ZipArchive.vcproj' or './iPodWizard.sln'
2. Select 'Unicode MFC Static' configuration (Win32)
3. Build the ZipArchive project
4. Copy the new 'Zip.lib' file from './zip/Release Unicode MFC Static' to the root folder

#### CLI building:
1. Open source folder in Command Prompt
2. Run 'build_firmware.bat'
   Builds the support source files into './Release'
3. Run 'build.bat'
   Builds the resources, copies 'PixoNames.txt', 'iPW.ini', and links ./Release/iPodWizard.exe
4. Run ./Release/iPodWizard.exe

If you modify the source, run both scripts in order to link the modified files together.
You may need to delete the ./Release folder if linking fails.

#### Common problems:
1. If building from the CLI, "Microsoft Visual Studio 2005 was not found"
- Run the scripts from a VS2005 Command Prompt
- Your VS2005 install may be in the wrong directory
2. When building, "LNK1104: cannot open file "Release\iPodWizard.exe"
- './Release/iPodWizard.exe' is currently running. Close it, or if it's frozen, close from task manager.
3. Various missing .obj or unresolved external symbol errors
- Scripts ran in the wrong order. Ensure './build_firmware.bat' is ran before './build.bat'

#### Optimisation & Configuration:
Release: /O2 /Ob2 /Oi /Ot /Oy /GF

Whole program: /GL with /LTCG at the link

Static MFC: /MT

Unicode, x86 (32-bit)

The scripts build at the highest speed settings above. Reducing the speed will reduce the size of the program. There is no detectable change in performance of the program.

Releases on this page were built at the highest optimisation settings.

The ZipArchive library in './zip' is copyright
2000 - 2006 by Tadeusz Dracz under GNU GPL V2.0
License can be found in the ZipArchive folder.

#### A.I. Disclosure
The program and the command table was made with assistive tools from Claude Code and local LLM’s. I understand the moral, ethical & personal critics of A.I. tools, and as an artist and designer, the negative impact of A.I. has been felt in my own studies. I don’t believe that this program would ever have been updated without this assistance, and with the only recompilation attempts I was a part of stagnating, I have been trying to find help in recompiling and fixing this program. I have personally bug tested and gathered feedback with a group of 8 both new & experienced users. All project management & design roles have been done by myself with input from real people, which A.I. had no part of. I have over 30 pages in my sketchbook just for UI design, which I then built by hand in VS Studio 2005 and flow charts used to help make the iPW experience as streamlined as possible, something A.I. simply could not do.
