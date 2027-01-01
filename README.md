Bash
cd /path/to/your/game-folder

cat << 'EOF' > README.md
# Tethered

1–4 player co-op underwater salvage horror game where divers share physical oxygen tethers, haul heavy wrecks, and survive proximity-chat chaos.

## Concept
Dive with up to three friends from a cramped diving bell into sunken cruise ships, freighters, and research subs. Strip out server racks, safes, and rare artifacts to hit your three-day corporate quota—then drag them back before your oxygen drops, your lines tangle, or something in the dark snaps your cord.

## Core Features
- **Physical Tethers:** Oxygen hoses connect divers to the diving bell and can snag, tangle, or get bitten.
- **Underwater Proximity Voice Chat:** Muffled comms, hull-blocked shouts, and panicky bubbles.
- **Awkward Physics Salvage:** Two-player hauls through tight corridors punish greed and bad coordination.
- **Threats:** Sound-hunting eels, light-luring drifters, and sudden hull breaches.
EOF

cat << 'EOF' > .gitignore
# Unity
[Ll]ibrary/
[Tt]emp/
[Oo]bj/
[Bb]uild/
[Bb]uilds/
[Ll]ogs/
[Uu]ser[Ss]ettings/
*.csproj
*.sln
*.suo
*.tmp
*.user
*.userprefs
*.pidb
*.booproj
*.svd
*.pdb
*.mdb
*.opendb
*.VC.db
*.pidb.meta

# Unreal
Binaries/
DerivedDataCache/
Intermediate/
Saved/
*.VC.db
*.opensdf
*.opendb
*.sln
*.suo
*.xcodeproj
*.xcworkspace

# OS / Editors
.DS_Store
Thumbs.db
.vs/
.vscode/
.idea/
EOF

git init
git add README.md .gitignore
git commit -m "Initial commit: Tethered game concept and ignore rules"
git branch -M main
git remote add origin https://github.com/yabderrazak2020-hue/Tethered-salvage.git
git push -u origin main
