# Hi, I'm Swayam

I'm a final year Computer Science student in Bengaluru, graduating in July 2027. I build Python services and work with Linux, PostgreSQL and AWS.

I like figuring out what happens when something goes wrong. That started with a Flask process I could crash on purpose. Getting it running again led to a second project about keeping enough evidence to explain the outage.

[LinkedIn](https://www.linkedin.com/in/swayam-h) · [Email](mailto:SwayamHiremath@outlook.com)

## Selected projects

<table>
<tr>
<td width="42%"><a href="https://github.com/sevenhiremath/twiggy-genie"><img src="https://raw.githubusercontent.com/sevenhiremath/twiggy-genie/main/docs/images/home.jpg" width="340" alt="The first screen of Twiggy Genie, with photos to pick a kind of food and a button that lets AI help"></a></td>
<td><strong><a href="https://github.com/sevenhiremath/twiggy-genie">Twiggy Genie</a></strong><br><br>
A food ordering app you talk to. It finds a dish, builds the cart and waits for a yes before it orders. It got 47 of 52 eval tasks right and broke no diet, allergy or budget rules.<br><br>
<a href="https://twiggy-genie-jet.vercel.app">Try the app</a> · <a href="https://github.com/sevenhiremath/twiggy-genie#eval-results">See the eval results</a></td>
</tr>
<tr>
<td width="42%"><a href="https://github.com/sevenhiremath/refund-consistency-lab"><img src="https://raw.githubusercontent.com/sevenhiremath/refund-consistency-lab/main/docs/screenshots/desk.png" width="340" alt="HISAAB refund desk showing refunds that need an answer alongside paid and pending ones"></a></td>
<td><strong><a href="https://github.com/sevenhiremath/refund-consistency-lab">HISAAB (Refund Consistency Lab)</a></strong><br><br>
A refund desk for small online stores. It sends each refund once even if someone clicks twice or the server crashes after paying, and asks a person when the provider sends conflicting answers.<br><br>
<a href="https://refund-consistency-lab.onrender.com">Try the demo</a> · <a href="https://github.com/sevenhiremath/refund-consistency-lab#how-it-works">How it works</a></td>
</tr>
<tr>
<td width="42%"><a href="https://github.com/sevenhiremath/blastradius"><img src="https://raw.githubusercontent.com/sevenhiremath/blastradius/main/docs/screenshots/overview.jpg" width="340" alt="BlastRadius tracing an alert through a service dependency graph"></a></td>
<td><strong><a href="https://github.com/sevenhiremath/blastradius">BlastRadius</a></strong><br><br>
Built for Graph Hacks 2026. It follows service dependencies in FalkorDB to find which customers an incident reaches and which deployment might have caused it. The demo data is synthetic.<br><br>
<a href="https://github.com/sevenhiremath/blastradius/blob/main/docs/walkthrough.mp4">Watch the walkthrough</a> · <a href="https://github.com/sevenhiremath/blastradius/blob/main/docs/queries.cypher">Read the graph queries</a></td>
</tr>
<tr>
<td><a href="https://github.com/sevenhiremath/incidentlens"><img src="https://raw.githubusercontent.com/sevenhiremath/incidentlens/main/docs/list-performance.svg" width="340" alt="PostgreSQL query count and response time comparison"></a></td>
<td><strong><a href="https://github.com/sevenhiremath/incidentlens">IncidentLens</a></strong><br><br>
A Django service that links failed checks, application errors and recovery events. I traced repeated queries to a filter inside the service list. A page went from 29 queries to 3, cutting p95 response time by 49.5% in a synthetic PostgreSQL benchmark.<br><br>
<a href="https://github.com/sevenhiremath/incidentlens/blob/main/docs/demo.md">See the outage walkthrough</a> · <a href="https://github.com/sevenhiremath/incidentlens/blob/main/docs/performance.md">Verify the numbers</a></td>
</tr>
<tr>
<td width="42%"><a href="https://github.com/sevenhiremath/coverageproof"><img src="https://raw.githubusercontent.com/sevenhiremath/coverageproof/main/docs/screenshots/guided-demo.png" width="340" alt="CoverageProof showing answered and unanswered security checks"></a></td>
<td><strong><a href="https://github.com/sevenhiremath/coverageproof">CoverageProof</a></strong><br><br>
A security assessment report that also shows which checks never ran. Each live check needs a person to approve it, and the result goes into a PDF.<br><br>
<a href="https://github.com/sevenhiremath/coverageproof/blob/main/samples/current-owned-http/assessment-nov9.pdf">Read a sample report</a> · <a href="https://github.com/sevenhiremath/coverageproof#application-workflow">See the workflow</a></td>
</tr>
<tr>
<td><a href="https://github.com/sevenhiremath/edge-Interview-analysis-main-"><img src="https://raw.githubusercontent.com/sevenhiremath/edge-Interview-analysis-main-/main/docs/dashboard.jpg" width="340" alt="Interview dashboard with fictional sample data"></a></td>
<td><strong><a href="https://github.com/sevenhiremath/edge-Interview-analysis-main-">Edge Interview Analytics</a></strong><br><br>
My final year project runs on a CPU. It lines up transcript words with speaker segments so an interviewer's question and a candidate's answer can be measured separately. The preview uses fictional data.<br><br>
<a href="https://github.com/sevenhiremath/edge-Interview-analysis-main-#how-a-word-gets-a-speaker">Follow one word</a> · <a href="https://github.com/sevenhiremath/edge-Interview-analysis-main-/blob/main/scripts/check_alignment.py">Inspect the tests</a></td>
</tr>
</table>

## More projects

| Project | What it is |
| --- | --- |
| [Self healing infrastructure](https://github.com/sevenhiremath/self-healing-infrastructure) | Restarts Flask with systemd and replaces EC2 instances with Terraform. The [local experiment](https://github.com/sevenhiremath/self-healing-infrastructure#try-it-locally) shows what a restart loses. |
| [RepairSlip](https://github.com/sevenhiremath/repairslip) | Turns a spoken phone repair handover into a numbered receipt. |
| [Kubernetes reliability lab](https://github.com/sevenhiremath/kube_reliability_lab) | Tests a failed rollout and the rollback. |
| [Speech prototype with Vosk](https://github.com/sevenhiremath/edge-interview-analytics-prototype) | The earlier version of Edge Interview Analytics. |
| [Flutter contacts app](https://github.com/sevenhiremath/contacts-app-flutter) | Practice app for adding, searching and favouriting contacts. |
