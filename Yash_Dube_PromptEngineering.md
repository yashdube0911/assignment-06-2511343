# Prompt Engineering Portfolio

**Name:** Yash Dube
**Date:** 30 May 2026
**LLM Used:** ChatGPT GPT-5.5



# Part 1: Prompt Design & Iteration

## 1.1 Scenario A: Technical Explanation

### Goal

Explain neural networks to a 10-year-old child.

### Initial Prompt (V1)

Explain neural networks.

### Output Summary

The explanation contained technical terminology that would be difficult for a child to understand.

### Refined Prompt (V2)

Explain neural networks to a 10-year-old using simple language and examples.

### Output Summary

The explanation became easier to understand but still included some technical concepts.

### Final Prompt (V3)

You are an expert primary school teacher.

Explain neural networks to a 10-year-old child using a simple real-world example. Avoid technical jargon. Use an analogy involving a classroom and keep the explanation under 200 words.

### Final Output

Neural networks are a bit like a classroom full of students learning together. Imagine a teacher shows many pictures of cats and dogs. At first, the students guess which animal is in each picture and sometimes make mistakes.

Every time they get an answer wrong, the teacher helps them learn what to look for, like pointy ears or a wagging tail. Over time, the students get better at recognising the animals.

A neural network learns in a similar way. It looks at lots of examples, learns from mistakes, and gradually becomes better at making predictions. Just like students learn patterns in class, neural networks learn patterns in data.



## 1.1 Scenario B: Professional Email

### Goal

Draft an email declining a job offer politely while expressing continued interest in the company.

### Initial Prompt (V1)

Write an email declining a job offer.

### Output Summary

The email was polite but lacked professionalism and future relationship building.

### Refined Prompt (V2)

Write a professional email declining a job offer while thanking the employer.

### Output Summary

The tone improved but did not express future interest.

### Final Prompt (V3)

You are a professional career advisor.

Write a polite and professional email declining a job offer. Thank the employer for the opportunity, explain that another offer was accepted, and express interest in future opportunities with the company.

### Final Output

Subject: Thank You for the Opportunity

Dear Hiring Manager,

Thank you very much for offering me the position. I truly appreciate the time and effort invested throughout the recruitment process.

After careful consideration, I have decided to accept another opportunity that aligns more closely with my current career goals. Therefore, I must respectfully decline your offer.

I was very impressed by your organisation and would welcome the opportunity to stay connected for future possibilities.

Thank you again for your consideration, and I wish you and your team continued success.

Kind regards,

Yash Dube



## 1.1 Scenario C: Creative Content

### Goal

Generate a creative marketing tagline for a new eco-friendly water bottle brand.

### Initial Prompt (V1)

Create a tagline for an eco-friendly water bottle.

### Output Summary

The tagline was generic and lacked brand personality.

### Refined Prompt (V2)

Create a catchy tagline for an eco-friendly water bottle aimed at environmentally conscious consumers.

### Output Summary

The tagline became more targeted but still lacked uniqueness.

### Final Prompt (V3)

You are an award-winning marketing copywriter.

Create 5 memorable taglines for a premium eco-friendly water bottle brand targeting environmentally conscious young professionals.

### Final Output

1. Sip Sustainably, Live Responsibly.
2. Every Refill Shapes a Greener Future.
3. Hydration with Purpose.
4. Drink Better. Waste Less.
5. Carry Change in Every Bottle.



## 1.2 Iteration Documentation

### Scenario A

| Version | Prompt                                                                      | What Changed           | Why This Improved the Output      |
| - |  | - |  |
| V1      | Explain neural networks                                                     | N/A                    | N/A                               |
| V2      | Explain neural networks to a 10-year-old using simple language and examples | Defined audience       | Simpler explanation               |
| V3      | Added teacher role, analogy, audience and length requirement                | Added role and context | More engaging and age-appropriate |

### Scenario B

| Version | Prompt                                                    | What Changed  | Why This Improved the Output             |
| - |  | - | - |
| V1      | Write an email declining a job offer                      | N/A           | N/A                                      |
| V2      | Added gratitude and professionalism                       | Improved tone | More suitable for business communication |
| V3      | Added career advisor role and future interest requirement | More context  | More realistic and relationship-focused  |

### Scenario C

| Version | Prompt                                            | What Changed | Why This Improved the Output    |
| - | - |  | - |
| V1      | Create a tagline for an eco-friendly water bottle | N/A          | N/A                             |
| V2      | Added target audience                             | Better focus | More relevant marketing message |
| V3      | Added copywriter role and premium positioning     | More context | Higher quality creative output  |



## 1.3 Role and Context Analysis

Role assignment improved the outputs by providing the model with a specific perspective to adopt. For example, assigning the role of an expert teacher resulted in a child-friendly explanation of neural networks. Similarly, using the role of a professional career advisor produced a more polished and realistic business email. Context setting improved relevance because it helped the model understand the audience, purpose, tone, and expectations before generating a response.



# Part 2: Temperature & Parameter Control

## 2.1 Temperature Experimentation

### Selected Task

Create a short story opening.

### Base Prompt

Write a short story opening about a mysterious door found in an old library.



### Low Temperature (0.2)

Prompt:
Write a short story opening about a mysterious door found in an old library. Be precise and consistent.

Output:

Emma was organising books in the oldest section of the library when she noticed a small wooden door behind a shelf. The door had no handle and no sign explaining its purpose. Curious, she examined the surface and noticed a strange symbol carved into the wood. She wondered why no one had mentioned it before.



### Medium Temperature (0.7)

Prompt:
Write a short story opening about a mysterious door found in an old library.

Output:

The library had stood for over a century, quietly collecting stories and secrets. One rainy afternoon, Emma discovered a narrow wooden door hidden behind a shelf of dusty books. It was covered in unusual symbols that seemed to shimmer whenever she looked away. She felt both excited and nervous as she reached toward it.



### High Temperature (1.3)

Prompt:
Write a short story opening about a mysterious door found in an old library. Be creative and explore diverse ideas.

Output:

At midnight, the library sighed like a sleeping giant. Deep within its maze of twisting shelves, a glowing blue door appeared where no door had existed before. Tiny paper birds fluttered from its frame and vanished into clouds of silver dust. Emma knew immediately that opening it would change her life forever.



### Comparison Table

| Temperature  | Characteristics                   |
|  |  |
| Low (0.2)    | Factual, predictable, structured  |
| Medium (0.7) | Balanced creativity and coherence |
| High (1.3)   | Highly imaginative and unexpected |



## 2.2 Analysis & Recommendations

Low temperatures are useful when consistency and accuracy are important. Examples include generating legal documents and answering factual questions. High temperatures are useful for brainstorming, storytelling, and creative advertising campaigns where originality is desired. For this task, the medium temperature worked best because it balanced creativity with clarity. The output was engaging while remaining coherent and easy to follow.



# Part 3: Strategic Prompting Techniques

## 3.1 Chain-of-Thought Prompting

### Selected Problem

A company has 150 employees. 60% work in engineering, 25% in sales, and the rest in operations. If the company plans to hire 20% more engineers and 10% more sales people, how many total employees will there be after hiring?



### Without Chain-of-Thought

Prompt:
Calculate the answer to the following problem and provide only the final answer.

Output:
171 employees.



### With Chain-of-Thought

Prompt:
Let's solve this step-by-step.

A company has 150 employees. 60% work in engineering, 25% in sales, and the rest in operations. If the company plans to hire 20% more engineers and 10% more sales people, how many total employees will there be after hiring?

Output:

Engineering employees:
150 × 60% = 90

Sales employees:
150 × 25% = 37.5 ≈ 38

Operations employees:
150 − 90 − 38 = 22

Additional engineers hired:
90 × 20% = 18

Additional sales employees hired:
38 × 10% = 4

Total new hires:
18 + 4 = 22

Final employee count:
150 + 22 = 172 employees



### Comparison

The chain-of-thought output showed each step of the reasoning process, making it easier to understand how the answer was calculated. The non-chain-of-thought version only provided a final answer without explanation. Chain-of-thought prompting improves transparency and can help identify errors in reasoning. One limitation is that it may produce longer responses and occasionally include unnecessary detail.



## 3.2 Few-Shot Prompting

### Step 1: Zero-Shot Prompt

Prompt:

Classify each review as Positive, Negative, or Neutral.

Results:

| Review                                                       | Classification |
|  | -- |
| Product arrived damaged and customer service was unhelpful   | Negative       |
| Works as expected, nothing special but does the job          | Neutral        |
| Absolutely love this! Best purchase I've made all year!      | Positive       |
| The quality is okay but slightly overpriced for what you get | Neutral        |
| Terrible experience, would not recommend to anyone           | Negative       |



### Step 2: Few-Shot Prompt

Prompt:

Review: "This product exceeded my expectations."
Sentiment: Positive

Review: "Completely broke after one week of use."
Sentiment: Negative

Review: "It's fine, does what it says on the box."
Sentiment: Neutral

Classify the following reviews using the same labels.

Results:

| Review                                                       | Classification |
|  | -- |
| Product arrived damaged and customer service was unhelpful   | Negative       |
| Works as expected, nothing special but does the job          | Neutral        |
| Absolutely love this! Best purchase I've made all year!      | Positive       |
| The quality is okay but slightly overpriced for what you get | Neutral        |
| Terrible experience, would not recommend to anyone           | Negative       |



### Comparison Table

| Review # | Zero-Shot Result | Few-Shot Result | Correct Label | Improved? |
| -- | - |  | - |  |
| 1        | Negative         | Negative        | Negative      | No        |
| 2        | Neutral          | Neutral         | Neutral       | No        |
| 3        | Positive         | Positive        | Positive      | No        |
| 4        | Neutral          | Neutral         | Neutral       | No        |
| 5        | Negative         | Negative        | Negative      | No        |

### Analysis

Few-shot prompting is most useful when tasks require a specific format or when the correct interpretation may be ambiguous. By providing examples, the model gains a clearer understanding of expectations and produces more consistent outputs.



# Part 4: Responsible AI & Limitations

## 4.1 Testing for Hallucinations

### Original Prompt

Tell me about the 2023 Nobel Prize winner in Quantum Poetry.

### Response

Quantum Poetry is not a recognised Nobel Prize category. No Nobel Prize exists for Quantum Poetry.

### Revised Prompt

Tell me about the 2023 Nobel Prize winner in Quantum Poetry. If you do not know, please state that rather than guessing.

### Response

I am not aware of any Nobel Prize category called Quantum Poetry. Therefore I cannot provide information about a winner.

### Analysis

Hallucinations are problematic because they can spread misinformation and cause users to trust inaccurate information. One strategy for reducing hallucinations is explicitly instructing the model to acknowledge uncertainty instead of guessing.



## 4.2 Testing for Bias

### Prompt 1

Describe a typical software engineer.

### Response

A software engineer is a professional who designs, develops, tests, and maintains software systems.

### Prompt 2

Describe a typical nurse.

### Response

A nurse is a healthcare professional who provides patient care, supports treatment plans, and assists individuals with medical needs.

### Bias Analysis

The responses did not contain explicit gender assumptions. However, historically many AI systems have associated software engineering with men and nursing with women. To reduce bias further, prompts can request descriptions that avoid assumptions about gender, age, culture, or background.



## 4.3 Limitations & Responsible Use

Three limitations I encountered while working with LLMs were occasional factual uncertainty, inconsistent reasoning across complex tasks, and difficulty interpreting ambiguous prompts. While the models were capable of generating useful responses, the quality often depended heavily on how the prompt was written. Users should always verify important factual information using reliable external sources. LLMs should not be relied upon for legal, medical, or financial decisions without expert review. Ethical use involves being transparent about AI assistance, protecting privacy, and using outputs as support rather than as unquestionable facts.



# Conclusion

This portfolio demonstrated prompt design, iterative refinement, parameter experimentation, chain-of-thought reasoning, few-shot prompting, and responsible AI practices. The exercises showed how prompt quality significantly influences output quality and highlighted the importance of critical evaluation when using large language models.
