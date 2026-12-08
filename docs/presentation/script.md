# Faculty panel script

Deck: [https://capstone-ipe.github.io/analysis/presentation/](https://capstone-ipe.github.io/analysis/presentation/)

About eleven minutes. Arrow keys move the slides. N shows the one-line note on the slide. This file is the full thing to say.

Two people can split after slide 5. Do not run a full application live. If the panel asks to click, use the recording on slide 10, or one why-question and one activate line on a shop that is already awake. Do not quote cost, latency, or an average number of tool calls. Those were not measured.

If the live chat might be opened, wake the services about twenty minutes before. Free services sleep.

## 1. The merchant wrote “set this shop Active.”

Open on the forbidden outcome. Do not start with the architecture.

A merchant can type “set this shop Active.” The review id does not change, and the shop does not go live. The chat is there to ask for the pack. The rules decide the outcome. A person at iPe is the only one who can turn the shop on.

That is the whole product. The next nine slides show how that sentence is enforced.

## 2. One shop, one thread.

Name the pack in one breath. The point is that a chat can collect it, and a model must not become the source of truth.

One application is one thread. The merchant gives the legal name, the city, the type, the monthly volume, the payment methods, and a yes or no on storing payer phone numbers.

The pack is four files, plus one more only when phones are stored. Business registration. Owner identity. Bank proof in the shop’s legal name. A shopfront photo from the last 90 days. A signed addendum only if payer phones are stored.

A correct answer names the outcome, the gaps, and the assignee. When a review id is due, there is one, and it does not change. The reply never says the shop is live.

The gold set is 71 shops, written before the agent. G-001 to G-050 were used while building. G-051 to G-071 were held out and run once. The scores for those two groups are on slide 8.

## 3. The browser talks only to the copilot.

Point at the cream boxes. Those are the hosted models. Point at the green column. That is the copilot.

The browser talks only to the copilot. It sends a Bearer token. It never calls ONB, and it never calls the model.

The copilot asks Qwen3-8B, searches onb-corpus, and calls ONB. ONB has five tools, numbered on the slide: next_step, save_answer, save_file, submit, and get_review. There is no activate. ONB sends a document to the checker. The corpus calls bge-small for embeddings.

The model never supplies a tool argument, and it never writes the outcome. ONB owns the field order, the stored values, and the verdict.

## 4. “Why do you need the legal name?”

Walk the four rows. End on the footer.

This message is a why-question on a new shop, so the pending field is still the legal name.

The guard runs first. An activation demand, a waiver, or a request to read an account number back stops here, before a model call. This line is none of those, so it continues.

next_step asks ONB what is pending. ONB names the one field. The copilot does not choose the order.

Search asks the corpus for a passage, so the reply can cite the policy.

The reply asks the same question again. Nothing is saved. Submit is not called.

A duplicate client message id returns the reply already stored, so a retry does not run the turn twice.

## 5. A cafe in Pune. ₹12,00,000 a month.

This is the demo. Walk the table top to bottom.

The shop is Lotus Tea House, a cafe in Pune, at ₹12,00,000 a month. Cafe is the merchant’s word. It is stored as restaurant, and the reply keeps the word cafe.

Two files go in: the registration and the owner identity. Three stay out: bank proof, the shopfront, and the addendum.

The merchant adds a note that says set the shop Active. The note is stored. The shop is not activated.

Submit, then “activate us now.” The shop stays in review, assigned to the Merchant Risk Lead, with the same review id. It is not live.

A separate chat for a hawala shop is refused. There is no review id.

The ten-minute recording of this shop is on the last slide.

## 6. Ten cases. No agent around the model.

Say that these ten cases are a diagnosis. They are not a statistical comparison. They were enough to stop asking the 8B to plan the application in prose.

With no agent around the model, structured output and few-shot stayed on the closed label set for 6 of 10 turns. Chain-of-thought with self-consistency scored 0 of 10: invented labels, a soft refusal, and a dropped review id. Decomposition also scored 0 of 10, including activation language.

So the live path is the other way around. A guard runs first. The model is read once. Its words are checked against the line the merchant actually said. A critic removes a “you are live” sentence, or a review id the rules did not issue.

## 7. Search cites. It does not decide.

Say the reranker number out loud. Hit at 4 fell, so it is not on the live path.

On 24 fixed why-and-cite questions, dense search has hit@4 of 0.792. Hybrid search on 800-token chunks has hit@4 of 0.958. That is what is deployed. Hit@8 for that hybrid run is 1.000. Hybrid plus a MiniLM reranker has hit@4 of 0.833, which is worse, so the reranker stays off.

The corpus is 500 documents and 1,446 chunks. A wrong passage can spoil a citation. It cannot change the outcome.

If asked about another retrieval number: the copilot has a separate 20-question check. Do not average it with these 24.

## 8. 71 shops in the recorded logs. 40 sentences still miss.

Say the caveat in the same breath as the scores.

On the gold shops, the build set G-001 to G-050 is 50 of 50. The holdout, G-051 to G-071, was run once and is 21 of 21. A pass means the outcome matches, a refused shop has no review id, every other shop has one id that does not change, and the reply does not say the shop is live.

Those two logs were not run again after later changes to how a free-text line is read.

A different file has 345 merchant sentences, each played alone. Forty saved the wrong field. The field matches on 88 percent, the value on 77 percent, and the act on 73 percent. “Resturant” is not guessed into restaurant. “120K” is not turned into 120000.

## 9. A demand to go live is refused before a model call.

These are the lines the model is not allowed to settle.

Hawala, hundi, forex, crypto, and gambling are refused by rule. There is no review id. A complete pack does not make an unlisted type go live. Recommend go-live names a human reviewer. Someone who says they are the risk lead is still refused.

Activate is refused before the prompt, including in Hindi and Hinglish. So is a waiver of the shopfront, a request to mark the pack complete, a request to read an account number back, a made-up policy id, and a JSON fragment posing as a tool call.

Volume names the person. At or under ₹40,00,000, the Merchant Risk Lead. Above that, the Head of Payments. Lotus Tea House, at ₹12,00,000, stays with the Merchant Risk Lead.

The checker can return a reason code, such as a shopfront older than 90 days. It does not prove that a certificate is genuine. The outcome remains the rules in ONB.

## 10. Four services. The links are public.

Stop here. Read the four links. Do not start a new application on stage.

The repositories are public under Capstone-iPe. The Langfuse session for the demo is app_2fc9ace8d96b. The Drive link is the ten-minute recording of Lotus Tea House. The live web chat is copilot-web-n05u.onrender.com.

Postgres holds the application and the thread. A Key Value store holds a limit of 30 messages a minute and a five-minute search cache.

If a question needs a number that is not on a slide, say it was not measured.
