# Table of contents:
[Introduction](#introduction)

[Issues and Pull requests](#issuesandprs)

[Signing your commits](#dco)

[Javadoc](#javadoc)

[Logging](#logging)

[Exceptions](#exceptions)

[TODOs in the code](#todos)

<a name="introduction"/>

# Introduction
idrac-demo really encourages anyone to contribute and to make our system better. We ask contributors, however, to read this guide carefully and follow the established guidelines. We don't claim this is perfect, so these guidelines will change over time as we feel that it is not complete or appropriate. Suggestions on how to improve this guide for contributors are also welcome. 

<a name="issuesandprs"/>

# Issues and Pull requests
To produce a pull request against idrac-demo, follow these steps:
- **Create an issue**: Create an issue and describe what you are trying to solve. It doesn't matter whether it is a new feature, a bug fix, or an improvement. **All pull requests need to be associated to an issue**. See more here: [Creating an issue](https://github.com/StreamingDataPlatform/idrac-demo/wiki/Contributing#creating-an-issue)
- **Issue branch**: Create a new branch on your fork of the repository. Typically, you need to branch off master, but there could be exceptions. To branch off `master`, use `git checkout master; git checkout -b <new-branch-name>`.
- **Push the changes**: To be able to create a pull request, push the changes to origin: `git push --set-upstream origin <new-branch-name>`. I'm assuming that `origin` is your personal repo, _e.g._, `<gituser>/idrac-demo.git`.
- **Branch name**: Use the following pattern to create your new branch name: `issue-number-description`, _e.g._, `issue-1023-reformat-testutils`.
- **Create a pull request**: Github gives you the option of creating a pull request. Give it a title following this format `Issue ###: Description`, _e.g., `Issue 1023: Reformat testutils`. Follow the guidelines in the description and try to provide as much information as possible to help the reviewer understand what is being addressed. It is important that you try to do a good job with the description to make the job of the code reviewer easier. A good description not only reduces review time, but also reduces the probability of a misunderstanding with the pull request.
- **Merging**: If you are a committer, see this document: [Guidelines for Committers](https://github.com/StreamingDataPlatform/idrac-demo/wiki/Guidelines-for-committers)

Another important point to consider is how to keep up with changes against the base the branch (the one your pull request is comparing against). Let's assume that the base branch is `master`. To make sure that your changes reflect the recent commits, we recommend that you rebase frequently. The command we suggest you use is:

```
git pull --rebase upstream master
git push --force origin <pr-branch-name>
```

**Very important**: in the above, I'm assuming that:
* `upstream` is `idrac-demo/idrac-demo.git`
* `origin` is `youraccount/idrac-demo.git`

The rebase might introduce conflicts, so you better do it frequently to avoid outrageous sessions of conflict resolving.

<a name="creatingissue"/>

## Creating an issue
When creating an issue, there are two important parts: title and description. The title should be succinct, but give a good idea of what the issue is about. Try to add all important keywords to make it clear to the reader. For example, if the issue is about changing the log level of some messages in the code, then instead of saying "Log level" say "Change log level in the code". The suggested way includes both the goal where in the code we are supposed to do it.

For the description, there three parts:
- *Problem description*: Describe what it is that we need to change. If it is a bug, describe the observed symptoms. If it is a new feature, describe it is supposed to be with as much detail as possible.

- *Problem location*: This part refers to where in the code we are supposed to make changes. For example, if it is bug in the client, then in this part say at least "Client". If you know more about it, then please add it. For example, if you that there is an issue with `AbstractJob`, say it in this part.

- *Suggestion for an improvement*: This section is designed to let you give a suggestion for how to fix the bug described in the *Problem description* or how to implement the feature described in that same section. Please make an effort to separate between problem statement (*Problem Description* section) and solution (*Suggestion for an improvement*).

We next discuss how to create a pull request.

<a name="creatingpr"/>

## Creating a pull request

When creating a pull request, there are also two important parts: title and description. The title can be the same as the one of the issue, but it must be prefixed with the issue number, e.g.:
```
Issue 724: Change log level in the code
```

The description has four parts:
- **Changelog description***: This section should be the two or three main points about this PR. A detailed description should be left for the *What the code does* section. The two or three points here should be used by a committer for the merge log.
- **Purpose of the change**: Say whether this closes an issue or perhaps is a subtask of an issue. This section should link the PR to at least one issue.
- **What the code does**: Use this section to freely describe the changes in this PR. Make sure to give as much detail as possible to help a reviewer to do a better job understanding your changes.
- **How to verify it**: For most of the PRs, the answer here will be trivial: the build must pass, system tests must pass, visual inspection, etc. This section becomes more important when the way to reproduce the issue the PR is resolving is non-trivial, like running some specific command or workload generator.

<a name="dco"/>

# Signing your commits
We require that developers sign off their commits to certify that they have permission to contribute the code in a pull request. This way of certifying is commonly known as the [Developer Certificate of Origin (DCO)](https://developercertificate.org/). We encourage all contributors to read the DCO text before signing a commit and making contributions.

To make sure that pull requests have all commits signed off, we use the Probot DCO [plugin](https://probot.github.io/apps/dco/).

## Signing off a commit

### Using the git command line
Use either `--signoff`or `-s` with the commit command. See this [document](https://probot.github.io/apps/dco/) for an example.

Make sure you have your user name and e-mail set.
The `--signoff | -s` option will use the configured user name and e-mail, so it is important to configure it before the first time you commit. Check the following references: 

- Setting up your github user name [[reference](https://help.github.com/articles/setting-your-username-in-git/)]
- Setting up your e-mail address [[reference](https://help.github.com/articles/setting-your-commit-email-address-in-git/)]

### Using InteliJ
Intellij has a checkbox in the top-right corner of the Commit Dialog named `Sign-off commit`. Make sure you also enter your correct email address in the `Author` box right above it.

### Using Eclipse
The EGit plugin supports signing commits. See [their instructions](https://wiki.eclipse.org/EGit/User_Guide/One_page). To enable it by default, in Window -> Preferences -> Team -> Git -> Commiting under "Footers" check "Insert Signed-off-by".

### Using Sourcetree
When you commit right above where you enter the commit message on the far right, the "Commit options..." pull down has a "Sign Off" option. Selecting it will enable it for the commit. There is no configuration to force it always to be on.

## I have forgot to sign-off a commit in my pull request
There are a few ways to fix this, one such a way is to squash commits into one that is signed off. Use a command like:

```
git rebase --signoff -i <after-this-commit>
```

where `<after-this-commit>` corresponds to the last commit you want to maintain as is and follow the instructions [here](https://git-scm.com/docs/git-rebase#_interactive_mode).
  
<a name="codestyle"/>

# Code Style
The base for these is [Oracle Code Conventions](http://www.oracle.com/technetwork/java/codeconvtoc-136057.html) - a pretty verbose document, if you have time to read it.


<a name="javadoc"/>

# Javadoc Guidelines
The base for these is the [Oracle JavaDoc Conventions](http://www.oracle.com/technetwork/articles/java/index-137868.html). The items below supersede that document.

Javadoc scopes (from highest to lowest):
- **Scope 1.** All client-visible APIs (contracts and classes we expect the users to consume in order to make use of idrac-demo) and all publicly visible code in `common` (which we treat as stuff we'd like to have in the JRE but is not there).
- **Scope 2.** Inter-application contracts and APIs (i.e., SegmentStore contracts used by Client or Controller and Controller contracts used by SegmentStore or Client).
- **Scope 3.** Intra-application contracts used by various components in that application that are not exposed outside.
- **Scope 4.** Individual components and types (classes, interfaces and enums) within an application. This includes "package-private" types, public nested types, as well as any non-private method, field or constructor.
- **Scope 5.** Non-public nested types and private methods. Essentially everything else.

Refer to the scopes above for each type of Javadoc listed below. Please note that these are minimum requirements - it is always encouraged to be more detailed with Javadoc for a particular type of component.

- **Types** (**Classes**, **Interfaces** and **Enums**)
    - Scopes 1-4 types should have a description explaining the purpose of the type.
    - Scope 1 Classes: should include a small code example of how to use.
    - Scope 1-4 enums should have a description on each enum value explaining its meaning.
    - Javadoc required for Scopes 1-4 and recommended for Scope 5.
- **Constructor**
    - Default text for a constructor should be `Creates a new instance of the <class-name> class.`. If the constructor does something unusual, it should be described here.
    - Javadoc required for Scopes 1-4.
- **Methods**
    - Should include descriptive text (not just reiterating method name). Scope 1 requires sample usage, where appropriate.
    - `@params` tag for every argument and generic type
    - `@throws` tag for every checked exception. Runtime exceptions are not required, however if those exceptions are used in an unusual way, it is highly recommended documenting that here.
        - If declaring a common exception (i.e., `@throws StreamingException`, then list possible sub-exceptions under this tag and under what conditions they arise).
        - If the method returns a type extending from `Future` (i.e., executes asynchronously), do not include exceptions that the returned future can be failed with (see below how to document this). Only include exceptions that are thrown synchronously.
    - `@returns` tag required for all non-getter methods.
        - If the method returns a type extending from `Future` list all possible exceptions the returned future may fail here. Do not include them in the `@throws` tag.
    - If a method overrides a method from a super class or interface it is not necessary to add Javadoc to it as long as it has the `@Override` annotation.
    - Javadoc required for Scopes 1-4 and recommended for Scope 5.

Other miscellaneous things of importance:
- In addition, any check imposed by checkstyle or the Javadoc Compiler that results in a warning or error should be fixed rather than suppressed. 
- For Lombok auto-generated getters and setters (done via `@Data`, `@Getter` or `@Setter` annotations) the Javadoc should be set on the field itself. There is no need to add the `@return` or `@param` docs as they will be auto-generated.

## Example:
This example is for Javadoc illustration purposes only; the methods have been left empty on purpose and no guarantees are made as to the correctness of the code or the design of the class.
```
/**
 * Represents an asynchronous processor for general items.
 *
 * @param <ItemT> Type of items to process.
 */
public class ItemProcessor<ItemT> implements AutoCloseable {
    /**
     * Defines how many items we can have in the queue at any given time.
     */
    public static final int MAX_QUEUE_SIZE = 1000;
    private final Queue<ItemT> queue;
    private final Executor executor;
    private final Consumer<ItemT> itemProcessor;

    /**
     * Keeps track of how many items have been completed since the creation of this ItemProcessor.
     */
    @Getter
    private int completedItemCount;

    /**
     * Creates a new instance of the ItemProcessor class.
     *
     * @param itemProcessor A Consumer that will be invoked on each item to process.
     * @param executor      An Executor to use for background operations.
     */
    public ItemProcessor(Consumer<ItemT> itemProcessor, Executor executor) {
    }

    @Override
    public void close() {
    }

    /**
     * Gets a value indicating the number of items in the queue.
     */
    public int getQueueSize() {
    }

    /**
     * Queues the given item for processing.
     *
     * @param item    The item to process.
     * @param timeout A timeout for the operation. The item will not be processed if the timeout elapsed prior to this 
     *                timeout expiring.
     * @return A CompletableFuture that, when completed, will indicate the item has been processed. If an exception occurred,
     * it will be completed with the causing exception. Notable exceptions:
     * * {@link java.util.concurrent.TimeoutException} If the given timeout expired prior to processing the item.
     * * {@link io.idrac-demo.common.ObjectClosedException} If this instance of ItemProcessor has been closed prior to processing
     * the item.
     */
    public CompletableFuture<Void> process(ItemT item, Duration timeout) {
    }

    private void executeNextItem() {
    }
    
    private class QueueItem{
        QueueItem(ItemT item, CompletableFuture<Void> result){
        }
        private final ItemT item;
        private final CompletableFuture<Void> result;
    }
}
```
<a name="logging"/>

# Logging

To be consistent on what log levels mean what, use the following as a rough guide:

* Errors - Something bad happened that can't be automatically be handled, e.g., "There is no configured endpoint to connect to", "Data from X is corrupted".
* Warnings - Something bad has happened that can be handled, but you still might want to alarm on if there is a ton of them, e.g., "A connection has dropped".
* Info - Anything that would be required to be known by someone looking at a log to understand the state of the server in order to make sense of a strange error that happened subsequently. Note that this should not be frequent or very detailed that it imposes a significant performance penalty, e.g., "Connecting to host X."
* Debug - Information that is useful for debugging, it could be frequent and detailed. Keep in mind that occasionally we will want to run in production with debug on, so there should be some effort to minimize the impact to performance. E.g., "Event published successfully"
* Trace - Anything too detailed or frequent to be Debug. We do not expect production systems to run with trace level enabled.

Full stack traces should be logged at Error levels, but never at info levels or below. They should be logged at Warn level only if it is likely to have anything interesting. (e.g., A connection drop would not).

<a name="exceptions"/>

# Exceptions
## Throwing exceptions
1. **Specificity**
    - Applicability: everywhere.
    - Make sure you throw adequate/specific exceptions, so that when someone does catch them, or when they see it in a log, they have a better idea on what to do.
        - Example 1: Do not throw general "Exception" - unless you have no other choice.
        - Example 2: Do not throw general "IOException" if you have a more specific exception that derives from IOException.
        - Example 3: Do not throw general IllegalStateException if you have a more specific exception. It is OK to use Preconditions.checkState to throw this, (see below), but in case you want to indicate an object has been closed and is no longer usable, you should use ObjectClosedException (which derives from IllegalStateException, but delivers a more specific message) - callers can still catch IllegalStateException (which will handle both), or they may decide to catch ObjectClosedException and take action based on that alone.
    - Create specific exceptions that derive from a general exception (example: ObjectClosedException extends IllegalStateException) See [below](#exception-structure)
    - Declaring exceptions
        - You should declare each type of checked (non-runtime) exception that you may throw
        - It is desirable to aggregate some of these into their closest parent exception (i.e., IOException is good, but Throwable is not OK) if the list is longer than 4 , but you need to document them in the method's JavaDoc.
            - Ex1: if you have E1, E2, E3, E4 extend IOException, and method foo() throws all of them, it is OK for foo() to declare it throws IOException (provided its JavaDoc describes everything).
            - Ex2: If you have E1, E2, E3, E4 extend IOException, but method foo() throws only E1 and E2, then foo() must declare it throws E1 and E2.
2. **API/3rd party exceptions** 
    - Applicability: in those modules/classes dealing directly with external (non-idrac-demo, non Java-library) components.
    - Rethrow external exceptions wrapped in your own exception so you still have a trace of the original, without forcing the caller to have a hard dependency on that external API. Not doing this would break encapsulation - your code's users would need to know how your code works and design around it.
        - A deviation from this rule is acceptable when the original is a type built into Java that makes sense. However, bear in mind that if you are working on an abstraction layer (such at Tier 1/2/Cache abstraction), then you may want to translate the actual implementation's exceptions into your own standard; otherwise every time you change the implementation you'll get a different set of exceptions, which may cause the calling code not to behave properly.
3. **Preconditions**
    - Applicability
        - Public methods arguments
        - Constructor arguments (especially in those constructors which just store an argument into a private member)
    - Usage
        - Check whether the operation is valid given the current state of the object
            - Preconditions.checkState()
            - Exceptions.checkNotClosed - for those objects implementing AutoCloseable.
        - Check whether the arguments are valid
            - Preconditions.checkNotNull for null arguments
            - Exceptions.checkNotNullOrEmpty for string arguments that cannot be null or empty
            - Preconditions.checkArgument will generally satisfy the rest 
        - Check out Preconditions and Exceptions for a whole list of checks that can be used.
4. **Assertions**
    - Applicability:
        - Private methods arguments
        - Non-trivial computations
    - Usage
        - Use assertions (assert <statement> : <string message>) to validate that your input/output/invariant is as expected
    - Notes 
        - Assertions are not enabled by default in Java. It is highly recommended you run your JVM with the "-ea" options to enable this locally.
            - If you want assertions that always fire, consider doing "if(<statement>) { throw new AssertionError(<string message>);}". This will always execute like regular Java code regardlessof whether "-ea" is passed or not.
        - If assertions are disabled, or if <statement> is false, the statement on the right (<string message>) is never evaluated, and it will have no consequences.

## Catching exceptions
1. If you don't know what to do with an exception, don't catch it.
2. When catching an exception, never print it to the console, whether using System.out.print or Exception.printStackTrace. This is ok for your own local development, but it makes no sense in a service environment.
3. Don't catch, log and then rethrow the exception, because this results in the exception being duplicated in the log.
    - When rethrowing the exception, make sure you include the original exception as "cause" - otherwise it will be lost.
4. When catching multiple exceptions that are handled with the same logic, the Java 8 multi-catch is preferred to using a parent class.
5. Never silently swallow exceptions. Even if you think it's impossible for an exception to be thrown (but its method declares so), consider using @SneakyThrows or rethrowing it as a RuntimeException (see below)
    - "Silently" means just catching and doing absolutely nothing about it. It is OK if the exception is expected behavior and you properly handle the exception, without rethrowing it.
    - @**SneakyThrows**
        - For the specific case where you know with certainty an exception cannot occur, (i.e., the IOException when writing to a ByteArrayOutputStream) @SneakyThrows can be used to force the compiler to treat the exception as a runtime exception when it is naturally a checked exception. Because it hides the exception from callers @SneakyThrows should be used judiciously, only where this behavior is desired.
        - It can be used to allow an exception that is expected and handled to be thrown through an intermediate class who's signature prohibits it. When doing a CompletableFuture.thenApply(...) the function is not allowed to throw, even though if it does the exception is handled correctly by causing the future to fail with the corresponding exception. So rather than wrapping the checked exception in a Runtime which would lose the type, it can be annotated with @SneakyThrows so that the exception does not have to be wrapped in runtime and then unwrapped by the caller.
6. Catching **Throwable**
    - Java has Exceptions and Errors. Both inherit from Throwable. Normally you need to only catch Exception, but in rare occasions you may need to catch Throwable (i.e. AssertionError is an Error) so that you may fail a Future that someone else may be waiting for.
    - If you need to catch Throwable, ALWAYS check if it's safe to do anything with it. Use ExceptionHelpers.mustRethrow() to verify if it's a terminal exception (OutOfMemory/StackOverflow). If so, you need to rethrow the exception immediately and not do anything else.
7. Catching **InterruptedException**
    - When you catch InterruptedException it removes the interrupt from the thread. For this reason, if something throws InterruptedException you should use Exceptions.handleInterrupted() or FutureHelpers.getAndHandleExceptions() if it is coming from a future. This ensures that the current thread will also be interrupted.

## Exception Structure
1. Consider having all idrac-demo exceptions (except runtime exceptions (NullPtr, InvalidState, InvalidArgument)) derive from a common class - this will make it easier to spot & manage:
    - **IdracDemoException**: top-level exception.        
2. Guidelines for when you are creating an exception type, deciding if it is runtime or checked
    - **Runtime exceptions** should be used in cases where the caller cannot reasonably be expected to do anything about it. IllegalArgmentException and IllegalStateException are good examples of what should be RuntimeExceptions
    - **Checked Exceptions** should be used in cases where the caller will almost certainly be handling the exception. An example of this would be an exception on an RPC.

<a name="todos"/>

# TODOs in the code
We don't like TODOs in the code. It is really best if you sort out all issues you can see with the changes before we check the changes in. However, if you exceptionally need to leave a TODO comment in the code, we ask you to:

1. Create an issue explaining the remaining work that needs to be done
1. Reference the issue number in the comment

E.g., // TODO: Writing to /dev/null sounds like a bad idea (Issue #666) 