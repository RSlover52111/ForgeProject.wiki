# Here are the instructions on how to use it (via GitHub Codespaces)
**What you will need:**
- A GitHub account
- A browser

**Step by step instructions:**
1. If not already, create a GitHub account and visit https://github.com/codespaces (you might have to login to your github account).
2. Click on a green button that says "New codespace".
3. On the repository row, click "Select a repository".
4. Copy and paste this URL: https://github.com/RSlover52111/ForgeProject, then click "Create Codespace"
5. Locate the terminal at the bottom of the screen. Run the following commands. Hit enter after you are done typing:
  - chmod +x setup-mc.sh
  - ./setup-mc.sh
6. Wait for it to set up (this might take around 20-30 minutes).
7. After it is done setting up, run the following commands. Hit enter after you are done typing:
  - chmod +x start-xpra-mc.sh
  - ./start-xpra-mc.sh
8. After you see a check in terminals, Go to the ports tab and click the globe icon to open it.
9. After you open the web xpra desktop, click the three lines on the top left corner of the screen.
10. Click start -> System Tools -> LXTerminal.
11. Run the following command. Hit enter after you are done typing:
  - cd Forge-Project-1.20.X
  - chmod +x ./gradlew
  - ./gradlew runClient
12. It will automatically launch Minecraft Forge after ./gradlew runClient. Have fun!
