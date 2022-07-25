> This section will be to explain the vulnerabilities regarding good web security practices.

## Introduction

As developers, we must be as safe as possible when developing a software product.

Sometimes, we need to adjust our standards to try to intend complete and cover all vulnerabilities. Understand that nothing it will maintain covered.

> Before all, we need a tool that requirements scanner ex. [nodejs scanner](https://github.com/ajinabraham/nodejsscan) or [Synk](https://snyk.io/).

In order of analysis, I've documented the vulnerabilities of this project with Snyk.

After of initialize account and add the project to inspect, We have a little dashboard with a resume of our vulnerabilidades.

![snyk](https://github.com/Three-Points/zentrity/blob/development/project/assets/snyk.png)

### Inspect vulnerabilities

Sometimes, we have some inspections thats show _a false positives_.

> A **false positive** is an identification showing a vulnerability that is not necessarily true.

For example, we have the next example:

<p align="center">
  <img src="https://github.com/Three-Points/zentrity/blob/development/project/assets/snyk_false.png" alt="Snyk false" />
</p>

Here, the tool reported an issue by `hardcode passwords in code`. So, because is a simple seed applied will depend if is a private repository or take a real risk between user cases.

After, we have the next example:

<p align="center">
  <img src="https://github.com/Three-Points/zentrity/blob/development/project/assets/snyk_true.png" alt="Snyk true" />
</p>

Where the application needs a secure way against CSRF attacks by CORS.

Also, we can use Helmet to disable a headers thats express expose in environment development.