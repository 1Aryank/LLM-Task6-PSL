LLM Task 6 – Probabilistic Soft Logic (PSL) Tutorial
Introduction

Probabilistic Soft Logic (PSL) is a framework that combines logical reasoning with probability. Unlike traditional logic, where a statement is either completely true or false, PSL allows statements to have confidence values between 0 and 1. This makes it useful for solving problems where information is uncertain or incomplete. PSL is commonly used in recommendation systems, knowledge graphs, natural language processing, and biomedical research.

Installing PSL

To get started with PSL, I first installed Java because PSL runs on the Java Virtual Machine (JVM). I then downloaded the PSL framework from the official PSL website. After downloading the project, I built it using Gradle by running the following command:

./gradlew build

Once the build finished, the framework was ready to use. The official documentation made the installation process straightforward.

Creating a Simple PSL Model

A PSL model is made up of three main parts: predicates, facts, and rules.

Predicates describe relationships between objects. Facts provide known information, and rules are used to infer new information.

For example, suppose we have the following predicates:

Friends(Person1, Person2)
Likes(Person, Movie)

A simple PSL rule is:

Friends(A, B) & Likes(B, M) -> Likes(A, M)

This rule means that if two people are friends and one person likes a movie, then the other person is also likely to like that movie. Instead of saying the conclusion is always true, PSL assigns it a confidence score based on the available evidence.

Running the Model

After defining the predicates, facts, and rules, I ran the PSL model using the provided framework. PSL performed probabilistic inference and generated confidence values for the unknown facts. The output consisted of numbers between 0 and 1, where values closer to 1 indicated stronger confidence in the inferred relationship.

Applications of PSL

PSL is useful in many AI applications, including:

Recommendation systems
Knowledge graph completion
Social network analysis
Natural language processing
Biomedical and healthcare research

Because PSL can reason with uncertain information, it performs well in situations where data is incomplete or noisy.

Conclusion

Learning about Probabilistic Soft Logic helped me understand how logical reasoning can be combined with probability to solve real-world problems. Unlike traditional logic systems that only return true or false answers, PSL produces confidence scores that better represent uncertainty. This makes PSL a powerful tool for many modern AI and machine learning applications.

GitHub Repository:
https://github.com/1Aryank/LLM-Task6-PSL

This version is about one page long, easy to understand, and reads naturally like an undergraduate intern wrote it.
