<p align="center">
  <img src="https://readme-typing-svg.herokuapp.com?size=30&duration=2500&pause=800&color=FF61D2&center=true&vCenter=true&width=700&lines=Hello+I'm+Souvik+Naskar;AI+%26+ML+Enthusiast;Building+Cool+Projects;Learning+Everyday">
</p>

<p align="center">
  <img src="https://readme-typing-svg.herokuapp.com?color=0FF7FF&center=true&vCenter=true&width=600&lines=Hi+I'm+Souvik+Naskar;Aspiring+AI%2FML+Engineer;Learning+Python+%26+ML;Building+Real+World+Projetcs;Open+to+Internships+%F0%9F%9A%80" />
</p>

# Hi there 👋, I'm Souvik Naskar 

🎓 B.Tech Student  
🤖 AI/ML Engineer  
📍 India                                                                                                                         
 

<p align="center">
  <img src="https://img.shields.io/badge/Python-Developer-blue">
  <img src="https://img.shields.io/badge/AI-ML-green">
</p>

---

## 🚀 About Me
🚀 Aspiring AI/ML Engineer passionate about learning and building intelligent systems & passionate about building scalable  
🧠 I love working on projects that blend **data, intelligence, and engineering** to solve complex problems.

- 🌱 Currently learning **Python, Machine Learning & Data Structures**
- 💡 Interested in **Artificial Intelligence & Problem Solving**
- 🛠️ Building beginner projects in **AI/ML**
- 🤝 Open to collaboration and learning opportunities
- 📚 Exploring basic concepts of Machine Learning and AI

🎯 Goal: To become a skilled AI/ML Engineer by building real-world projects

---

## 🧠 Skills & Tools

<p align="left">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" height="40"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/numpy/numpy-original.svg" height="40"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/pandas/pandas-original.svg" height="40"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/scikitlearn/scikitlearn-original.svg" height="40"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/tensorflow/tensorflow-original.svg" height="40"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/git/git-original.svg" height="40"/>
</p>

---

## 📌 Current Goals
- ✔ Improve problem-solving skills  
- ✔ Build strong AI/ML projects  
- ✔ Learn Deep Learning basics
  
---

## 📊 GitHub Analytics

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=souviknaskar8&show_icons=true&theme=tokyonight&hide_border=true" height="180"/>
  <img src="https://streak-stats.demolab.com?user=souviknaskar8&theme=tokyonight&hide_border=true" height="180"/>
</p>

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=souviknaskar8&layout=compact&theme=tokyonight&hide_border=true" height="150"/>
</p>

---

## 📈 Contribution Graph

![Graph](https://github-readme-activity-graph.ashutosh-dwivedi0710.workers.dev/graph?username=souviknaskar8&theme=tokyo-night&hide_border=true&area=true)

---

## 📂 Projects

## 📂 Projects

<!-- PROJECTS:START -->
name: Update Projects

on:
  schedule:
    - cron: "17 */6 * * *"   # every 6 hours
  workflow_dispatch:          # manual "Run workflow" button

permissions:
  contents: write

jobs:
  update:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Rebuild the Projects section
        env:
          GH_TOKEN: ${{ github.token }}
          USERNAME: ${{ github.repository_owner }}
        run: |
          python3 - <<'EOF'
          import json, os, urllib.request

          user = os.environ["USERNAME"]
          repos, page = [], 1
          while True:
              req = urllib.request.Request(
                  f"https://api.github.com/users/{user}/repos?type=owner&per_page=100&page={page}",
                  headers={"Authorization": f"Bearer {os.environ['GH_TOKEN']}",
                           "Accept": "application/vnd.github+json"})
              with urllib.request.urlopen(req) as res:
                  batch = json.load(res)
              repos += batch
              if len(batch) < 100:
                  break
              page += 1

          # Skip forks, archived/private repos and the profile repo itself
          repos = [r for r in repos
                   if not (r["fork"] or r["archived"] or r["private"])
                   and r["name"].lower() != user.lower()]
          repos.sort(key=lambda r: r["created_at"], reverse=True)

          blocks = []
          for r in repos:
              title = r["name"].replace("-", " ").replace("_", " ")
              desc = " ".join((r["description"] or "Description coming soon.").split())
              desc = desc.replace("<", "&lt;").replace(">", "&gt;")
              lines = [f"### 🚀 {title}", desc, ""]
              if r["language"]:
                  lines.append(f"- **Main language:** {r['language']}")
              links = f"[💻 Code]({r['html_url']})"
              if r["homepage"]:
                  links += f" · [🌐 Live Demo]({r['homepage']})"
              lines.append(f"- {links}")
              blocks.append("\n".join(lines))

          start, end = "<!-- PROJECTS:START -->", "<!-- PROJECTS:END -->"
          with open("README.md", encoding="utf-8") as f:
              text = f.read()
          if text.count(start) != 1 or text.count(end) != 1 or text.index(start) > text.index(end):
              raise SystemExit("README.md needs one START marker followed by one END marker.")
          before = text.split(start)[0]
          after = text.split(end)[1]
          body = "\n\n".join(blocks)
          with open("README.md", "w", encoding="utf-8") as f:
              f.write(f"{before}{start}\n{body}\n{end}{after}")
          EOF

      - name: Commit if changed
        run: |
          git diff --quiet && exit 0
          git config user.name "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          git commit -am "Update projects section"
          git push
  <p align="center">
  <img src="https://readme-typing-svg.herokuapp.com?color=00FF00&lines=Will+Upload+Soon...;Working+On+More+AI/ML+Projects">
  </p>

  <p align="center"> <img src="https://media.giphy.com/media/ZVik7pBtu9dNS/giphy.gif" width="400"></P>    
  

 <p align="center">
  <img src="https://readme-typing-svg.herokuapp.com?color=00FF00&lines=Initializing...;Loading+More+AI+Models...">
 </p>

<!-- PROJECTS:END -->
---

## 📫 Connect with Me
- GitHub: https://github.com/souviknaskar8
- Linkedin: www.linkedin.com/in/souvik-naskar8

---

> “The best AI systems are not just trained — they’re engineered.”  

> “Learning step by step and building my future in AI/ML”*

⭐ If you like my projects, consider giving them a star!
---
## 👀 Profile Views
![](https://komarev.com/ghpvc/?username=souviknaskar8&color=blueviolet)
