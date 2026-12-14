# AIGP Preparation -- Day 1: AI Definitions and Terminology

**Study time:** 120 minutes\
**Focus:** AIGP Domain I foundations\
**Learning objective:** Understand fundamental AI terminology,
distinguish types of AI systems, and recognize how these concepts appear
in AI governance scenarios.

By the end of this session, you should be able to:

-   Define Artificial Intelligence, Machine Learning, and Deep Learning.
-   Distinguish traditional AI from Generative AI.
-   Explain foundation models, LLMs, and neural networks.
-   Describe training, inference, model parameters, and datasets.
-   Recognize AI terminology in governance scenarios.

------------------------------------------------------------------------

## Part 1. What is Artificial Intelligence?

Artificial Intelligence (AI) refers to the capability of a machine-based
system to perform tasks that typically require human intelligence, such
as:

-   Learning from data.
-   Recognizing patterns.
-   Understanding language.
-   Making predictions.
-   Solving problems.
-   Generating content.
-   Supporting decisions.

An AI system receives inputs and produces outputs such as predictions,
recommendations, decisions, or generated content.

### Enterprise example

An automotive company wants to predict when a vehicle component might
fail.

1.  The AI system receives historical vehicle maintenance data.
2.  It identifies patterns associated with failures.
3.  It predicts the likelihood of component failure.
4.  It recommends preventive maintenance.

The AI system supports human decision-making.

**Governance distinction:** AI does not automatically make a decision on
behalf of an organization. The level of autonomy and human involvement
depends on how the system is designed and deployed.

## Part 2. AI vs. ML vs. Deep Learning vs. Generative AI

These concepts are related, but they are not interchangeable.

### Relationship between the technologies

-   **Artificial Intelligence (AI):** The broad field of intelligent
    machine-based systems.
-   **Machine Learning (ML):** A subset of AI in which systems learn
    patterns from data.
-   **Deep Learning (DL):** A subset of machine learning that uses
    multi-layer neural networks.
-   **Generative AI:** AI that generates new content. Modern generative
    AI often uses deep learning and foundation models.

Generative AI is not simply the next level of deep learning. It is a
category of AI capability that can use deep learning architectures.

### A. Artificial Intelligence

AI is the broadest category.

Examples include:

-   Rule-based expert systems.
-   Machine learning models.
-   Robotics.
-   Natural language processing.
-   Computer vision.

### B. Machine Learning

Machine Learning is a subset of AI in which algorithms learn patterns
from data instead of relying entirely on explicitly programmed rules.

**Example:** Predicting customer churn based on usage, subscription
history, and customer behavior.

### C. Deep Learning

Deep Learning is a subset of machine learning that uses artificial
neural networks with multiple layers to learn complex patterns.

Examples include:

-   Image recognition.
-   Speech recognition.
-   Natural language processing.
-   Complex predictive modeling.

### D. Generative AI

Generative AI produces new content based on patterns learned during
training.

Examples include:

-   Text generation.
-   Image generation.
-   Code generation.
-   Summarization.
-   Conversational assistants.

**Exam tip:** Predictive AI estimates an outcome. Generative AI creates
new content. Some systems combine both capabilities.

## Part 3. Types of Machine Learning

Know these four concepts.

  -----------------------------------------------------------------------
  Type                    Meaning                 Example
  ----------------------- ----------------------- -----------------------
  Supervised learning     Learns from labeled     Predict equipment
                          data                    failure

  Unsupervised learning   Finds patterns in       Customer segmentation
                          unlabeled data          

  Semi-supervised         Uses labeled and        Image classification
  learning                unlabeled data          with limited labels

  Reinforcement learning  Learns through actions  Robotics and
                          and rewards             game-playing
  -----------------------------------------------------------------------

### Supervised learning

The model receives examples with known answers.

    Machine hours Failure
  --------------- ---------
            1,000 No
            2,000 No
            5,000 Yes
            6,000 Yes

The model learns the relationship between operating hours and failure.

### Unsupervised learning

The model receives data without predefined labels and identifies
patterns or groups.

**Example:** Grouping equipment into maintenance-behavior categories.

### Reinforcement learning

An agent interacts with an environment, takes actions, and receives
rewards or penalties.

**Example:** A robot learning how to navigate a warehouse efficiently.

## Part 4. Important AI Terminology

  -----------------------------------------------------------------------
  Term                                Meaning
  ----------------------------------- -----------------------------------
  Algorithm                           A set of computational instructions
                                      used to solve a problem

  Model                               A trained computational
                                      representation that produces
                                      outputs

  Dataset                             A collection of data used for AI
                                      activities

  Training                            The process of learning patterns
                                      from data

  Inference                           Using a trained model to produce an
                                      output

  Feature                             An input variable used by a model

  Label                               The target value in supervised
                                      learning

  Parameter                           A value learned by a model during
                                      training

  Hyperparameter                      A configuration set before or
                                      during training

  Ground truth                        The accepted reference answer or
                                      actual outcome

  Model drift                         Change in model behavior or
                                      performance over time

  Bias                                Systematic error or unfairness in
                                      data, design, or outcomes
  -----------------------------------------------------------------------

### Training vs. inference

**Training:** The model learns patterns from historical data.

**Inference:** The trained model processes new input and generates an
output.

Example:

-   Training: Teach an equipment-failure model using historical
    maintenance records.
-   Inference: Predict failure risk for a newly monitored asset.

**Governance implication:** Both stages require controls. Training
requires data quality, privacy, and fairness controls. Inference
requires performance monitoring, output validation, and appropriate
human oversight.

## Part 5. Generative AI Terminology

  -----------------------------------------------------------------------
  Term                    Explanation             Example
  ----------------------- ----------------------- -----------------------
  Foundation model        A model trained on      GPT
                          broad datasets that can 
                          be adapted to different 
                          tasks                   

  Large Language Model    A model designed to     GPT, Llama
  (LLM)                   process and generate    
                          language                

  Neural network          A computational         Deep learning model
                          architecture inspired   
                          by interconnected       
                          neurons                 

  Transformer             A neural network        Transformer-based GPT
                          architecture used by    models
                          many modern LLMs        

  Token                   A unit of text          A word or word fragment
                          processed by an LLM     

  Prompt                  Instructions or input   Asking an assistant to
                          provided to an AI model summarize a report

  Embedding               A numerical             Vector representation
                          representation of data  of an asset manual
                          that captures semantic  
                          relationships           

  Fine-tuning             Further training a      Adapting a model for a
                          pretrained model on     domain
                          specialized data        

  Hallucination           AI-generated            Invented maintenance
                          information that is     instructions
                          false or unsupported    

  Context window          The amount of           Document and
                          information a model can conversation context
                          process in a single     
                          interaction             
  -----------------------------------------------------------------------

### How a RAG system works

Retrieval-Augmented Generation (RAG) connects an LLM to an external
information source.

A typical RAG process:

1.  A user asks a question.
2.  The question is converted into an embedding.
3.  The system retrieves relevant information from a knowledge base.
4.  Retrieved information is provided to the LLM as context.
5.  The LLM generates a response.

### RAG vs. fine-tuning vs. prompt engineering

-   **RAG:** Retrieves relevant external information at inference time.
-   **Fine-tuning:** Changes model parameters through additional
    training.
-   **Prompt engineering:** Changes the instructions or context supplied
    to the model.

RAG does not automatically eliminate hallucinations. Retrieval quality,
source quality, and response validation remain important governance
considerations.

## Part 6. AI Systems: Autonomy and Decision-Making

An AI system can play different roles in a decision or workflow.

  -----------------------------------------------------------------------
  Type                    Description             Example
  ----------------------- ----------------------- -----------------------
  Assistive AI            Supports human          Predictive maintenance
                          decisions               recommendation

  Human-in-the-loop       A human reviews or      Engineer approves a
                          approves outputs        maintenance
                                                  recommendation

  Automated decision      Makes decisions with    Automated eligibility
  system                  limited or no human     decision
                          intervention            

  Autonomous AI           Performs tasks or       Agent that executes an
                          actions with a degree   approved workflow
                          of independence         
  -----------------------------------------------------------------------

These categories can overlap. For example, an AI agent can operate
autonomously within a workflow while still requiring human approval for
high-impact actions.

**AIGP perspective:** Governance must consider the consequences of an AI
output, the level of human oversight, the people affected, and the
ability to intervene.

## Part 7. Other Important AI Concepts

  -----------------------------------------------------------------------
  Concept                             Definition
  ----------------------------------- -----------------------------------
  Explainability                      Ability to explain how or why a
                                      model produced an output

  Interpretability                    Degree to which a human can
                                      understand a model's internal
                                      behavior

  Transparency                        Availability of information about
                                      an AI system and its operation

  Fairness                            Avoiding unjustified discrimination
                                      or inequitable outcomes

  Robustness                          Ability to perform reliably under
                                      different conditions

  Reliability                         Ability to perform consistently as
                                      intended

  Accountability                      Responsibility for AI system
                                      outcomes and governance

  Data drift                          Change in the statistical
                                      properties of input data

  Concept drift                       Change in the relationship between
                                      input variables and the target

  Red teaming                         Structured adversarial testing to
                                      discover vulnerabilities and
                                      undesirable behavior
  -----------------------------------------------------------------------

### Data drift vs. concept drift

Consider a predictive maintenance model trained using data from older
equipment.

-   **Data drift:** New equipment produces sensor readings with
    different distributions.
-   **Concept drift:** The relationship between sensor readings and
    actual failures changes.

Both can affect model performance and may require monitoring.

## Part 8. Day 1 Exam Knowledge Check

These are original practice questions, not actual IAPP exam questions.

### Questions

**1. Which statement best describes Artificial Intelligence?**

A. A system that only follows predefined instructions\
B. A machine-based system that produces predictions, recommendations, or
decisions\
C. A database containing historical information\
D. A programming language

**2. Which statement correctly describes the relationship between AI and
ML?**

A. AI and ML are identical\
B. ML is a subset of AI\
C. AI is a subset of ML\
D. ML only applies to robotics

**3. An organization uses historical labeled equipment data to predict
failures. Which learning approach is this?**

A. Unsupervised learning\
B. Reinforcement learning\
C. Supervised learning\
D. Generative learning

**4. What is inference?**

A. Training a model from scratch\
B. Using a trained model to generate an output\
C. Deleting training data\
D. Selecting hyperparameters

**5. Which best describes a foundation model?**

A. A database schema\
B. A model trained on broad data that can be adapted to multiple tasks\
C. A model that only performs arithmetic\
D. A fixed set of business rules

**6. What is the primary purpose of RAG?**

A. To retrain the LLM every time a question is asked\
B. To retrieve relevant external information and provide it as context
to an LLM\
C. To eliminate all AI risks\
D. To replace model evaluation

**7. Which activity changes a pretrained model's parameters through
additional training?**

A. Prompt engineering\
B. RAG\
C. Fine-tuning\
D. Inference

**8. An AI system provides a recommendation, but a human must approve
the action. What is this an example of?**

A. Unsupervised learning\
B. Human oversight\
C. Unrestricted autonomy\
D. Data drift

**9. A model's input data distribution changes over time. What is this
called?**

A. Concept drift\
B. Data drift\
C. Fine-tuning\
D. Inference

**10. Why is AI governance needed?**

A. To eliminate all human involvement\
B. To ensure AI systems are risk-managed, accountable, and appropriately
controlled\
C. To guarantee every AI prediction is correct\
D. To prevent organizations from using AI

### Answer Key and Explanations

  ------------------------------------------------------------------------
                      Question Correct answer        Explanation
  ---------------------------- --------------------- ---------------------
                             1 B                     AI systems can
                                                     generate predictions,
                                                     recommendations, or
                                                     decisions for defined
                                                     objectives.

                             2 B                     Machine learning is
                                                     one approach within
                                                     the broader field of
                                                     AI.

                             3 C                     The historical data
                                                     includes known
                                                     outcomes, making it
                                                     supervised learning.

                             4 B                     Inference is the
                                                     process of applying a
                                                     trained model to new
                                                     inputs.

                             5 B                     Foundation models are
                                                     broadly trained
                                                     models that can
                                                     support multiple
                                                     downstream
                                                     applications.

                             6 B                     RAG grounds
                                                     generation in
                                                     retrieved information
                                                     without necessarily
                                                     changing model
                                                     parameters.

                             7 C                     Fine-tuning performs
                                                     additional training
                                                     and can modify model
                                                     parameters.

                             8 B                     Human oversight
                                                     provides intervention
                                                     or approval over
                                                     AI-assisted
                                                     decisions.

                             9 B                     Data drift describes
                                                     changes in the
                                                     distribution or
                                                     characteristics of
                                                     input data.

                            10 B                     Governance
                                                     establishes
                                                     organizational
                                                     controls,
                                                     responsibilities, and
                                                     risk management
                                                     throughout the AI
                                                     lifecycle.
  ------------------------------------------------------------------------

**Suggested target:** Score at least 8/10 before moving on. This is a
learning target, not an official exam passing score.

## Part 9. Day 1 Revision Checklist

Be able to explain these ten concepts without looking at your notes:

1.  AI vs. ML vs. Deep Learning.
2.  Supervised vs. unsupervised learning.
3.  Training vs. inference.
4.  Model vs. AI system.
5.  Foundation model vs. LLM.
6.  Generative AI vs. predictive AI.
7.  RAG vs. fine-tuning.
8.  Data drift vs. concept drift.
9.  Assistive vs. autonomous AI.
10. Explainability, transparency, and accountability.

### Day 1 Completion Criteria

Before moving to Day 2:

-   [ ] Score at least 8/10 on the knowledge check.
-   [ ] Explain the difference between training and inference.
-   [ ] Explain how RAG works without confusing it with fine-tuning.
-   [ ] Describe one AI governance risk in a predictive maintenance
    system.

## References

Use the current IAPP AIGP Body of Knowledge as the syllabus anchor.
Supplement it with authoritative AI terminology and governance
resources:

-   [IAPP -- AIGP Certification](https://iapp.org/certify/aigp/)
-   [NIST -- AI Risk Management
    Framework](https://www.nist.gov/itl/ai-risk-management-framework)
-   [NIST -- AI Risk Management Framework: Generative AI
    Profile](https://www.nist.gov/itl/ai-risk-management-framework/generative-artificial-intelligence)
-   [NIST -- AI glossary](https://csrc.nist.gov/glossary)

------------------------------------------------------------------------

## Next Lesson

**Day 2 -- Types of AI Systems**

Topics:

-   Traditional AI.
-   Machine Learning.
-   Deep Learning.
-   Generative AI.
-   Foundation Models.
-   Agentic AI.

The next lesson builds on these foundations and connects technical
concepts to AI governance implications.
