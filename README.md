![tolgakuzu · Backend development and automation](banner.svg)

I build software that checks what happens between an API response and the next action. I work mostly in **Python**, **SQL** and **JavaScript**.

### Featured project &nbsp; / &nbsp; [CvApplier](https://github.com/tolgakuzu/CvApplier)

**Would you trust a 9/10 job match?** My job matcher checks the model’s claims against the original posting and CV. In the demo, remove the SQL evidence. The score stays at 9/10 and the draft disappears.

**[Try the match lab ↗](https://tolgakuzu.github.io/CvApplier/)** &nbsp; · &nbsp; [Simulate a timeout](https://tolgakuzu.github.io/CvApplier/#delivery) &nbsp; · &nbsp; [Explore the code](https://github.com/tolgakuzu/CvApplier/tree/main/cvapplier)

| Question | How I handle it |
| --- | --- |
| Does the evidence exist? | [Check each quote](https://github.com/tolgakuzu/CvApplier/blob/main/cvapplier/checks.py) against its source after validating the model response with Pydantic. |
| What if the connection drops? | [Reserve the attempt in SQLite](https://github.com/tolgakuzu/CvApplier/blob/main/cvapplier/ledger.py) before a simulated handoff so a retry cannot send twice. |
| How can someone reproduce it? | [Run the tests](https://github.com/tolgakuzu/CvApplier/blob/main/tests/test_decisions.py) with fictional records and HTTPX mock responses. |
