
## CodeZym Low Level Design Mock Interviewer

This is a Claude connector that lets you practice LLD mock interviews using CodeZym questions. It's now listed in Claude's connector directory.

It's free and also works on Claude's Free plan. You don't need CodeZym Premium, or even a CodeZym account.

Setup guide, example prompts and troubleshooting: [codezym.com/mcp](https://codezym.com/mcp)

---

**To add it:**

1. Open the CodeZym listing in Claude's connector directory: [claude.ai/directory/connectors/codezym](https://claude.ai/directory/connectors/codezym)
2. Add it from the listing.
3. Start a new chat and type something like: *"I want to practice parking lot design. Act as my AI interviewer."*

On a Team or Enterprise plan, an Owner first adds it in **Organization settings › Connectors**, then each member clicks **Connect**.

>
>#### Using another MCP client? 
>
>You can also add it as a custom connector. The same link, `https://codezym.com/mcp`, is the server URL.


**Tip:** try Claude's hands-free voice mode and talk through your design out loud. It feels much closer to a real interview. To turn it on, tap the sound-wave icon beside the microphone icon in the message box, then speak and pause when you're done.

---

**How it works:**

* You say what you want to practice: a topic (parking lot, rate limiter), a company (Amazon, Uber) or a level (SDE-1, SDE-2, Senior).
* Claude suggests 2–3 matching questions and you pick one.
* It runs the interview like a real round. You ask clarifying questions, then work through requirements, class design, code and design patterns. It only gives hints if you ask or get stuck, and you can pause anytime to have a concept explained.
* At the end you get a scorecard that rates requirements, class design, implementation, design patterns and communication from 1 to 4. It also includes a verdict for your level, your top 3 things to improve and a comparison with the reference solution.

The connector's tools are read-only, and it never sees your chat, only the request itself (like a question number or a company name).

---

**Coming soon:** ChatGPT and Gemini.