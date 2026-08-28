# Leibler

Our mission is to make post-training accessible to everyone.

Frontier labs post-train models on environments they build in house, with data nobody else has. Everyone else runs a general model and pays for it, on tasks where a smaller model trained on the right data would do as well or better. The gap is not the training recipe; recipes are published. The gap is the environment: an executable copy of the world your agent works in, with tasks that came from real use and a way to check that a task was done.

We are starting with that piece. [Kullback](https://github.com/leiblerdev/kullback) is an open-source harness that takes the traces your agent already produced and gives you back an environment: the data your runs touched, one function per tool that behaves the way the real tool was observed to behave, the rules your agent was told to follow compiled into checks, a simulated user who knows what the real user knew, and a verifier per task that looks at what changed in the world rather than at how the model talked about it. The rebuild is checked by replaying the recorded runs through it, on runs it did not see, before anything else happens. The claim we are out to earn, and have not made yet: a 2B parameter model post-trained in an environment Kullback built performs on the real tasks. The numbers get published either way.

An environment like that is the input to everything downstream. You can run any model through your own tasks and see, task by task, which ones it clears. You can route each task to the cheapest model that clears it. And you can post-train a smaller model on it, because every run inside it comes with a verdict you can trust.

Kullback is Apache-2.0. The design, the decision log and the research behind it are in the repository, and so is the list of what is not built yet. Contributions are welcome; `CONTRIBUTING.md` says how.

[leibler.dev](https://leibler.dev)
