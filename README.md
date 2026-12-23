# Agent skills from Aryan Shrivastava

Skills for AI agents and chatbots. Each one is a folder with a `SKILL.md` file
that tells the agent what to do.

## Skills

- **job-application-assistant** — fills out job, internship and fellowship
  applications in your browser: checks the posting for dealbreakers, drafts
  answers from your resume, attaches the right resume version, and saves a
  record of what you sent. It asks before submitting, unless you set a rule
  that says otherwise.

## How to use

With an agent that supports the `SKILL.md` format, copy the skill's folder into
your agent's skills folder. Then attach your resume and ask the agent to use the
skill ("fill out this application, but don't submit it: [link]").

To fill in forms, the agent needs a browser tool that can upload files, such as
[Claude in Chrome](https://support.claude.com/en/articles/12012173-get-started-with-claude-in-chrome)
or the [ChatGPT browser extension](https://learn.chatgpt.com/docs/chrome-extension).
Set it up first. The browsers built into the Claude and ChatGPT apps may not be
able to attach your resume.

Google Drive access is optional. With it, you only attach each resume once.
Without it, your records are saved as files.

With a plain chatbot, paste the body of `SKILL.md` into the chat, followed by
your resume, the job posting and the application questions. It can draft your
answers and write the record, but you fill in the form yourself.

The skill contains no personal data. Your details go in a private "Application
Profile" in your own Drive or files. If you fork this repository, keep your
profile, resumes and records out of it.

AI agents make mistakes, and some employers don't allow them. Check every
application before it goes out.

## Contributing

I use these skills myself and keep them up to date. If something doesn't work or
you have an idea, feel free to open an issue or a pull request.

## Prior art

There are many other AI tools for job applications. This skill was written with
Claude, based on my own job search. It uses the open
[Agent Skills](https://agentskills.io) format.
