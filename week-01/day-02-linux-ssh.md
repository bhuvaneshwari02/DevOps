#Day 2: Linux permissions & GitHub SSH
- Tested `chomd 755` on `test.sh`; stayed `644` due to NFTS / `core.filemode = false` in Git Bash.
- Verified `id` and `groups` (`gid=197121` warning is normal in MINGW64).
- Generated `ed25519` key ('~/.ssh/id_ed25519`), added it to `ssh-agent`, and registered the public key under GitHub Account Settings -> SSH and GPG keys.
- Verified `ssh -T git@github.com` and switched 'origin` to `git@github.com:bhuvaneshwari02/DevOps.git`.
