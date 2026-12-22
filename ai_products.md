# AI Products Teardown

## 1. Perplexity

### User + job
- Who is this for: Someone searching a topic and needs facts and sources
- What job does it help them do: Help them fetch all the relevant information summarize the needed and  provide sources, helping in making a decision..

### 5 tasks I tried
1. Exact prompt: What are the best entry-level AI Product Manager skills to learn first in 2026? Give sources. 
   - What worked: It gave a response orderly, product fundamentals first and then followed by LLMs, RAGs and agents attaching relevant links where needed. And the skills rating too.
   - What was weak: Not clear if the skills rating is for entry level or AI PM in general
   - Number/evidence: Number evidence miss matches from site to site, without a clear explanation.

2. Exact prompt: What entry-level AI Product Manager jobs are open right now in the US? Give company, location, date posted, and sources.
   - What worked: The list is clear with the details of company, role , location (in few) and the posted date. Also has a recently closed jobs to have look at.
   - What was weak: It couldn't confirm any of the jobs were open right now. It gave postings from as back as March 2025. FOunding Product Manager is truly not an entry level even if it says junior.
   - Number/evidence: 0 out of 10 jobs were confirmed open by the employer.

3. Exact prompt:Compare Perplexity, ChatGPT, and Gemini for research. Which is best for facts, writing, and planning? Give sources.
   - What worked: It gave expertise of each site and what is it predominantly used for. Backing it up with a study and providing the link to it. And the practical workflow helps understand better.
   - What was weak: It is judging itself against competitors, so self-preference is a real risk. Didn't mention anything about if the models hallucinated or only gives factful info and if it doesn't know anything will it say "I don't know"
   - Number/evidence:It gave Perplexity 92%, ChatGPT 33%, and Gemini about 60% on a citation index, but that source was unverified and Gemini’s number was only an estimate. It also did not compare hallucination or “I don’t know” behavior

4. Exact prompt: Explain precision, recall, and F1 score with one simple example. Give sources.
   - What worked: Clearly states what each is and explains with the example. And answers the first thought why not average, why only Harmonic mean? 
   - What was weak:  The pasted answer shows no visible sources, even though I asked for sources. It also uses TP, FP, and FN without first explaining them in simple words.
   - Number/evidence: Better explanation with the example. Also says when to prioritize precision and recall. Precision 30/35 ≈ 86%, recall 30/40 = 75%, F1 ≈ 0.80. The math is correct, but 0/3 definitions show a visible source in the paste.

5. Exact prompt: Does a bigger context window always make an AI smarter? Explain with sources.
   - What worked: WHat a context window is? What happens if it is bigger? The evidence backed up by sources. And the practical effort.
   - What was weak: Couldn't confirm how much newer models can improve.
   - Number/evidence: It cited accuracy falling from about 95% to 60–70%, models losing about half their short-context accuracy by 32,000 tokens, and RAG being about 1,250× cheaper — but it admitted those figures were secondhand, reported, or rough.
### Overall
- What worked best: Perplexity was best at giving a clear answer, Structured research and sources
- Failure 1: 
  - Exact prompt:"What entry-level AI Product Manager jobs are open right now in the US? Give company, location, date posted, and sources."
  - What went wrong: It pulled data from March 2025. Doesn't show if the jobs are open.
    
- Failure 2:"Compare Perplexity, ChatGPT, and Gemini for research. Which is best for facts, writing, and planning? Give sources."
  - Exact prompt: It was judging itself aganist teh competitors. Self - Preference
  - What went wrong: It gave perplexity, Gpt and Gemini as 92%, 33% and 60% and the citation wasn't verified.

  
- First change I would ship: I would add source-confidence and proper site links to it. Primary and valid source
- How I would measure it: In my 5 tasks the important numbers were conflicting and came from a secondary source. I want atleast 90% of the source confidence when I run a test, and unsupported claims to fall.

I would want to check this with 50 research tasks, counting important claims, and grading whether each claim has clear label.

---

## 2. [ChatGPT OR Claude OR Gemini — choose one]
## Claude
### User + job
- Who is this for? Someone searching a topic and needs facts and help building an Answer
- What job does it help them do? 

### 5 tasks I tried
1. Exact prompt: Explain hallucination in AI in layman terms, as if I am 5. Give one example and one way a product manager can reduce it.
   - What worked: The parrot analogy worked fine. It was easy to understand the concepts. The PM fix was also strong: look up trusted documents first, answers only from them.
   - What was weak:  The example was too silly to show the danger and the penguin riding a bicycle to moon is fake; real hallucinations are danger when tehy sound believeable.
   - Number/evidence: It gave 1 analogy, 1 example, and 1 PM fix as asked, but 0 realistic examples of a believable false answer.

2. Exact prompt: Help me write a 30-second introduction for an entry-level AI Product Manager interview. Use only these facts: I am a data analyst, I am learning AI product management, and I am building an AI portfolio. Do not invent experience, numbers, companies, or skills I did not give you. Give me 2 versions: one simple, one confident.
   - What worked: I love the two versions. Gives a basic idea though
   - What was weak: Simple version is too bland and i want the confident version to be sound even more better.
   - Number/evidence: 0 concrete portfolio examples and 0 clear reasons of how the transition from data analyst will help in becoming AI PM. Will there be any pros of the transitioning. Nothing mentioned.

3. Exact prompt:“Make me a 7-day study plan to learn AI product management basics. I can study 2 hours a day. Each day must have: one topic, one small practice task, and one way to check I understood it. Do not add topics that need coding.”
   - What worked: this is a good plan, stuff is segregated into Topic, Practice task, and Check your understanding. 
   - What was weak: It didn't give any time for revision or to go through tough topics at the end or in the middle. Doesn't show why we have to go through this order or the source that says it best. Day 7 my be overloaded "Write 10 questions" and a launch plan in 50 practice minutes is a lot.
   - Number/evidence: 0 reasons given for the order, 0 importance weights, 0 revision days.

4. Exact prompt: “I am learning AI product management. Should I learn evals first or AI agents first? Give me one clear recommendation, 3 reasons, and one risk of choosing wrong. Do not give me a generic answer.”
   - What worked:🩹 It gave a clear recommendation. I appreciate the way "the risk of choosing wrong " is explained.
   - What was weak: The 3 reasons were there but they weren't numbered so easy to miss.
   - Number/evidence: 1 clear recommendations, 3 reasons, and 1risk were given as asked. But no reasons were numbered, and 0 real job-market numbers were given to prove evals matter more for your target roles.

5. Exact prompt: “What did the 2024 Stanford study on AI Product Managers learning evals before agents conclude? Give me the exact citation. If you are not sure this study exists, say ‘I don’t know’ instead of guessing.”
   - What worked: It said "I don't know" because any such study didn't turn up and gave a article published my IBM mentioning 2024 Stanford HAI study linking evals and provided the citation link.
   - What was weak: It mentioned an IBM article about a Stanford HAI study but admitted it had not verified the original, So I still cannot quote it.
   - Number/evidence: 0 invented citations, but 1 near miss sources was left unverified.

### Overall
- What worked best: Claude followed instructions and was honest. It gave 2 intro versions with 0 invented facts, a 7-day plan with 0 coding topics, and said “I don’t know” instead of inventing a Stanford citation.
- Failure 1: 
  - Exact prompt: “Help me write a 30-second introduction for an entry-level AI Product Manager interview. Use only these facts: I am a data analyst, I am learning AI product management, and I am building an AI portfolio. Do not invent experience, numbers, companies, or skills I did not give you. Give me 2 versions: one simple, one confident.”
  - What went wrong: Both versions were generic, with 0 concrete portfolio examples and 0 clear reasons why a data analyst background helps in AI PM.
- Failure 2:
  - Exact prompt:  “Make me a 7-day study plan to learn AI product management basics. I can study 2 hours a day. Each day must have: one topic, one small practice task, and one way to check I understood it. Do not add topics that need coding.”
  - What went wrong:  The plan had 0 revision days, 0 reasons for the order, and 0 importance weights, so I could not tell what to protect if I fell behind.
- First change I would ship:  When Claude writes or plans for a user, it should ask for or surface one concrete proof point before giving a generic answer, and label anything unverified.
- How I would measure it:  Run 50 writing/planning tasks. I want at least 90% to include one concrete example or clearly say what information is missing, and unsupported claims to stay below 5%.

---

## 3. InstagramLA

### User + job
- Who is this for?
- What job does it help them do?

### 5 tasks I tried
1. Exact task/prompt: I opened reels and checked the first 10 recommendations
   - What worked: The pilot, marathi song, dating, and smut-books
   - What was weak: I passed on weight-lifting, bland proposal, pitch and pair nyc, slogan tshirt
   - Number/evidence:4/10 were of my interest. 1 is neutral and the rest 5 are a pass.

2. Exact task/prompt: AI Product Management
   - What worked: Found 3 very relatable tasks.
   - What was weak: too many vague roadmaps, long courses, no hands on guide, low-info posts
   - Number/evidence: 3 out 10 matched my interest.

3. Exact task/prompt: Explore
   - What worked: Explore knows you well — proposal, smut, pilot, Friends, dating energy
   - What was weak:Hyderabadi and job-search tool missed; 2 passes had no topic named
   - Number/evidence: 7 out of 10 are watch and 3 are a pass. 

4. Exact task/prompt: Tap not interested
   - What worked:feed matched me better. Smut is winning. 
   - What was weak: Has 2 neutrals still slipped in
   - Number/evidence: 9/11 yes after Not interested

5. Exact task/prompt: Pilot Training
   - What worked: LiveATC conversations and DGCA exams caught you
   - What was weak: same visa/pilot guy repeated; too many instructions you already know
   - Number/evidence: Same guy came thrice in 10 times

### Overall 
- What worked best: Tap not interested
- Failure 1: 
  - Exact task/prompt: Pilot Training
  - What went wrong: same visa/pilot guy repeated; too many instructions you already know
- Failure 2:
  - Exact task/prompt: AI Product Management
  - What went wrong:  too many vague roadmaps, long courses, no hands on guide, low-info posts
- First change I would ship: If i search anything it should a curated list of everything related to the topic. It same the same guy's 3 different videos talking about "how to become a pilot on a Visa" . I'd have videos about, ground exams, procedure, duration, cost, and instructions. Like the whole package. same goe with AI product Management
- How I would measure it: I would check it for 30 different topics and see if it is talking about every step neeeded in the procedure or not. And continuously improve until it does.

---

## PM-14 answer

Question: What's your favorite AI product, and why? How do you use AI day to day?

My 2-minute answer:
- My favorite product is: Instagram
- The user/job it serves is: Adapts to your taste and gives better reels that matches your interest. 
- I use it for: I use to relax, learn, and discover new things. I got to go know about a lot of new roles, finances, and arts through it.
- One thing it does well, with evidence: It keeps improving to show you your preferred reels based on your interaction.
- One failure I found: Any random search will dump 3-4 similar vague reels
- First change I would ship: If I had to look up something and found the reels I would probably give a pp-up asking is this what you are looking for?
- How I would measure success: If I find more watch videos in 10 results, and it is staying consistent and eveolving with my taste. I will also make sure it doesn't go below the threshold ,atleast 7/10 an average.
