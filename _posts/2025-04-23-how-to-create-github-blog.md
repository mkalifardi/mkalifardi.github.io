---
layout: post
title: "Building a Personal Blog with GitHub Pages and Jekyll"
date: 2025-04-23
tags: [github-pages, jekyll, blog-setup, ruby, git, vscode, tutorial]
---

Creating a personal blog does not necessarily require purchasing a domain, paying for web hosting, or learning complex web development frameworks. GitHub Pages provides a free alternative for hosting static websites, including personal blogs, portfolios, and technical documentation.

When I started building [mkalifardi.github.io](https://mkalifardi.github.io), my objective was to create a personal space where I could document what I learned, share technical knowledge, and keep track of my projects.

In this tutorial, I will explain how to create and publish a personal blog using GitHub Pages, Jekyll, Git, Ruby, and Visual Studio Code. The following steps are based on my experience setting up the website on Windows.

---

#### Step 1: Install the Required Tools

Before creating the website, you will need to install several tools and register for a GitHub account.

| Tool | Purpose | Download |
|---|---|---|
| Git | Version control and repository management | [git-scm.com](https://git-scm.com/) |
| Visual Studio Code | Editing website files and source code | [code.visualstudio.com](https://code.visualstudio.com/) |
| Ruby + DevKit | Running Jekyll and managing Ruby packages | [rubyinstaller.org](https://rubyinstaller.org/) |
| GitHub | Hosting the website and managing the remote repository | [github.com](https://github.com/) |

For Windows users, download the Ruby installer that includes DevKit. You can install Ruby on your preferred drive, for example, `D:\Ruby`.

Complete the MSYS2 installation when prompted by the Ruby installer, as some Ruby packages require additional development tools.

After completing the installation, open PowerShell and verify that Git and Ruby are available:

```bash
git --version
ruby -v
```

If both commands return their respective version numbers, you can proceed to the next step.

---

#### Step 2: Install Jekyll and Bundler

Jekyll is a static site generator that converts Markdown files, HTML templates, and configuration files into a complete website.

Bundler manages the Ruby packages and dependencies required by the website.

Install both packages using the following command:

```bash
gem install bundler jekyll
```

Verify the installation:

```bash
jekyll -v
bundle -v
```

Unlike a conventional content management system such as WordPress, Jekyll does not require a database. The website is generated from local files, which makes it relatively straightforward to maintain using Git.

---

#### Step 3: Create Your Blog Locally

Navigate to the directory where you want to store your website files.

For this example, I will use `mkalifardi.github.io` as the project name. Replace `mkalifardi` with your own GitHub username.

```bash
jekyll new mkalifardi.github.io
cd mkalifardi.github.io
```

Install the project dependencies:

```bash
bundle install
```

Once the dependencies have been installed, start the local development server:

```bash
bundle exec jekyll serve
```

Open your browser and navigate to:

[http://localhost:4000](http://localhost:4000)

You should now see the default Jekyll website running on your computer.

The local development server allows you to review changes before publishing them to GitHub. This is particularly useful when modifying the website layout, testing new features, or writing blog posts.

To stop the local server, press `Ctrl + C` in the terminal.

---

#### Step 4: Open the Blog in Visual Studio Code

From your project directory, run:

```bash
code .
```

Alternatively, open Visual Studio Code manually and select the project folder.

A typical Jekyll project contains the following files and directories:

```text
mkalifardi.github.io/
├── _posts/
├── _config.yml
├── _site/
├── .gitignore
├── Gemfile
├── Gemfile.lock
├── index.markdown
└── about.markdown
```

Each component serves a different purpose.

| File or Directory | Description |
|---|---|
| `_posts/` | Stores blog posts written in Markdown |
| `_config.yml` | Contains the main website configuration |
| `_site/` | Contains the generated website files |
| `Gemfile` | Defines the Ruby packages required by the project |
| `Gemfile.lock` | Records the installed dependency versions |
| `index.markdown` | Defines the homepage |
| `about.markdown` | Contains information about the website or its author |
| `.gitignore` | Specifies files and directories excluded from version control |

You can also create an `assets/` directory to store images, stylesheets, downloadable files, and other supporting materials.

The `_site/` directory is generated automatically by Jekyll and should generally not be edited directly.

---

#### Step 5: Configure Your Website

Open the `_config.yml` file to customise the website.

The following is a simplified example of my website configuration:

```yaml
title: mnote
description: A digital notebook for infrastructure, transport, and finance.
theme: minima
url: "https://mkalifardi.github.io"
baseurl: ""
```

The configuration file controls several aspects of the website, including its title, description, theme, and URL.

Depending on the theme and plugins you use, you can also configure:

- Author information and social media links
- Navigation menus
- Page layouts
- Search engine optimisation
- Website analytics
- Additional Jekyll plugins

After modifying `_config.yml`, restart the local development server to apply the changes.

For my website, I chose Minima because of its simple layout and emphasis on written content. A personal blog does not necessarily need a complex interface, particularly when its main purpose is documenting and sharing knowledge.

---

#### Step 6: Create Your First Blog Post

Jekyll stores blog posts in the `_posts/` directory. Each post follows a specific file naming convention:

```text
YYYY-MM-DD-post-title.md
```

For example:

```text
_posts/2026-12-11-my-first-blog-post.md
```

Open the file and add the following content:

```markdown
---
layout: post
title: "My First Blog Post"
date: 2026-12-11
categories: personal
---

This is my first blog post using Jekyll and GitHub Pages.

I created this website as a personal notebook to document
my learning, projects, and professional interests.
```

The section between the two sets of three hyphens is known as YAML front matter. It provides metadata that Jekyll uses to generate the webpage.

The remaining content is written in Markdown, which supports headings, tables, images, hyperlinks, mathematical expressions when appropriately configured, and code blocks.

This is one of the reasons I find Jekyll useful for technical writing. Blog posts can be created and maintained without having to write HTML for every page.

---

#### Step 7: Publish Your Blog to GitHub

Once the website is working locally, the next step is to publish it through GitHub Pages.

##### Step 7.1: Create a GitHub Repository

Log in to GitHub and create a new public repository using the following naming convention:

```text
username.github.io
```

In my case, the repository name is:

```text
mkalifardi.github.io
```

GitHub Pages uses this naming convention for personal websites.

When creating the repository, leave it empty if you already have an existing Jekyll project on your computer. There is no need to initialise it with a README, licence, or `.gitignore` file.

##### Step 7.2: Connect Your Local Project to GitHub

Before publishing, make sure your Jekyll theme and plugins are compatible with GitHub Pages if you intend to use its built-in Jekyll build process.

Open the terminal in your project directory and initialise a Git repository if one does not already exist:

```bash
git init
```

Set the main branch:

```bash
git branch -M main
```

Connect the local repository to GitHub:

```bash
git remote add origin https://github.com/mkalifardi/mkalifardi.github.io.git
```

Add the project files and create the first commit:

```bash
git add .
git commit -m "Initial blog setup"
```

Push the project to GitHub:

```bash
git push -u origin main
```

You may be prompted to authenticate your GitHub account during this process.

##### Step 7.3: Enable GitHub Pages

Open your repository on GitHub and follow these steps:

1. Navigate to **Settings**.
2. Select **Pages** from the sidebar.
3. Under Build and Deployment, select **Deploy from a branch**.
4. Select the `main` branch.
5. Select `/ (root)` as the publishing directory.
6. Click **Save**.

GitHub will build and deploy the website.

Once the deployment has been completed, the website will be accessible at:

[https://mkalifardi.github.io](https://mkalifardi.github.io)

You can monitor the deployment status through the Actions tab in your GitHub repository.

---

#### Step 8: Maintain and Update Your Blog

Publishing new content does not require repeating the entire setup process.

Whenever you create a new blog post or modify an existing page, preview the changes locally:

```bash
bundle exec jekyll serve
```

Once you are satisfied with the changes, commit and push them to GitHub:

```bash
git add .
git commit -m "Add new blog post"
git push
```

GitHub Pages will rebuild and publish the updated website.

My typical workflow consists of five steps:

1. Write or update content in Markdown.
2. Preview the website locally.
3. Review the changes.
4. Commit and push the files to GitHub.
5. Check the published website.

This workflow also provides a version history of the website, allowing previous changes to be reviewed or restored when necessary.

---

#### Common Issues

During the setup process, you may encounter several issues.

| Issue | Possible Solution |
|---|---|
| Ruby or Jekyll command is not recognised | Check whether Ruby is included in the system PATH |
| Missing Ruby dependencies | Run `bundle install` |
| Configuration changes are not reflected | Restart the local Jekyll server |
| Website theme differs between local and published versions | Check theme versions and GitHub Pages compatibility |
| Images are not displayed | Review file paths and filename capitalisation |
| Git push fails | Check repository permissions, authentication, and branch configuration |
| GitHub Pages deployment fails | Review the build logs under the Actions tab |

One issue worth paying particular attention to is the difference between local Jekyll dependencies and those supported by GitHub Pages. A website may work correctly on a local machine but display differently or fail to build after deployment.

If you require additional plugins or a newer Jekyll version that is not supported by the built-in GitHub Pages build process, you can consider using a custom GitHub Actions deployment workflow.

---

#### Final Thoughts

Building a personal website using GitHub Pages has been a useful learning experience for me. Beyond having a platform to publish articles, the process has helped me become more familiar with Git, Markdown, version control, and basic web development.

I use my website primarily as a personal notebook to document topics related to engineering, infrastructure, transport, finance, and programming. It also provides a place to revisit previous projects and organise knowledge that might otherwise remain scattered across documents and notebooks.

For students, researchers, and engineering professionals, GitHub Pages is a practical option for developing a personal knowledge repository without the cost and complexity of maintaining a conventional website.

The initial setup requires some familiarity with the terminal, but once the website is running, maintaining it becomes a relatively simple process.

---

#### Resources

- [GitHub Pages Documentation](https://docs.github.com/en/pages)
- [Jekyll Documentation](https://jekyllrb.com/docs/)
- [Jekyll Installation on Windows](https://jekyllrb.com/docs/installation/windows/)
- [Git Documentation](https://git-scm.com/doc)
- [RubyInstaller for Windows](https://rubyinstaller.org/)
- [Markdown Guide](https://www.markdownguide.org/)
- [Minima Jekyll Theme](https://github.com/jekyll/minima)
