# Changelog / Project updates!

Reason for creating this website = my plans are to post my understanding of philosophy topics, posting my course notes as I go through my philosophy minor. I also plan to post code and programming projects I create during my physics and astronomy degree. It is a place for me to express my knowledge in a public forum

The site is built using Quartz (https://github.com/jackyzha0/quartz) and is integrated with Git, GitHub, and Obsidian for content management.

1. **initial set-up**
Configured Git and GitHub for version control.
- Planned workflow:
  1. Use Obsidian to create and organize notes.
  2. Sync notes with Quartz content folder.
  3. Push updates to GitHub and deploy via GitHub Pages.

2. **Git and Local repository**
- Git commands used:
  git add .
  git commit -m "Message"
  git push origin v4

3. **Obsidian integration**
- Old notes from old obsidian vaults were copied into quartz/content/.
- Folder organization added within vault/content/ for better structure.
- Workflow: edit in Obsidian → build locally (using GitBash) → commit → push.

4. **Quartz layout and configuration**
- Main files:
- quartz.config.ts — site configuration
- quartz.layout.ts — page layout and components

5.** Adding components**

**Recent notes** = added the code to the quartz.layout.ts to the right of every notes
> Component.RecentNotes({ limit: 5 })

**Giscus comments** = 
- set up Giscus with the Github repository
- added the code to the quartz.layout.ts to the bottom of every note
> afterBody: [
>  Component.Comments({
>    provider: 'giscus',
>    options: {
>      repo: 
>      repoId: 
>      category: 
>      categoryId: 
>      lang: 'en'

### Summary
- Site is fully functional locally and deployable via GitHub Pages.
- Layout includes: Recent Notes component, Giscus comments
- Obsidian workflow synced with Git and Quartz content folder.
- GitHub Actions workflow deployed the site automatically.
- This page serves as a log of all steps, fixes, and configurations for future reference.


