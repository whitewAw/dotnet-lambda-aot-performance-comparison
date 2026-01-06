# .NET NativeAOT: Performance Revolution
## Speaker Script & Speech Notes

**Duration:** 45-60 minutes  
**Target Audience:** .NET engineers, architects, DevOps engineers

---

## 📑 PRESENTATION STRUCTURE

| Section			     | Slides | Topics                                |
|------------------------|--------|---------------------------------------|
| 1. Introduction		 | 1-3 	  | Title, problem statement, agenda	  |
| 2. Execution Models	 | 4-11   | Regular, R2R, NativeAOT comparison    |
| 3. Why AOT Matters	 | 12-14  | Serverless challenge, key benefits    |
| 4. Performance Results | 15-20  | Cold start, warm, memory, cost charts |
| 5. Implementation		 | 22-26  | Project configurations, build process |
| 6. Coding Patterns	 | 29-34  | Reflection solutions, JSON source gen |
| 7. Migration			 | 36-40  | 4-phase migration strategy            |
| 8. Decision Guide		 | 41-44  | When to use each approach			  |
| 9. Conclusion			 | 47-50  | Takeaways, resources, Q&A			  |

---

## SLIDE 1: Title Slide
**[Duration: 30 seconds]**

> "Good [morning/afternoon] everyone! Today we're going to talk about something that I believe is a genuine revolution in how we deploy .NET applications - Native AOT.
>
> By the end of this session, you'll understand why AOT can make your Lambda functions 7 times faster, use half the memory, and save you 73% on your AWS bill. And these aren't theoretical numbers - these are real benchmarks I'm going to share with you."

---

## SLIDE 2: The Problem We're Solving
**[Duration: 2 minutes]**

> "Let's start with a scenario many of you have probably experienced.
>
> A user makes a request to your serverless API. They wait... and wait... nearly 7 seconds pass before they get a response. That's not a network issue. That's not your business logic. That's your Lambda function waking up from a cold start.
>
> **[Pause for effect]**
>
> Cold starts are the Achilles heel of serverless .NET. They affect:
> - **User experience** - Nobody wants to wait 7 seconds for an API response
> - **Costs** - AWS charges you for that initialization time
> - **Architecture decisions** - Teams avoid serverless because of this problem
>
> This is especially painful in AWS Lambda, Azure Functions, and Google Cloud Functions where your code isn't running 24/7. Every time a new instance spins up, you pay this penalty.
>
> **[Ask audience]** How many of you have dealt with cold start issues in production? 
>
> Today, I'm going to show you how to essentially eliminate this problem."

---

## SLIDE 3: Agenda
**[Duration: 30 seconds]**

> "Here's what we'll cover today:
>
> First, we'll understand the three execution models available in .NET. Then we'll look at why NativeAOT is such a game-changer for serverless.
>
> The heart of this talk will be real performance benchmarks - actual numbers from AWS Lambda. Then we'll dive into implementation details and coding patterns you need to adopt.
>
> Finally, we'll discuss migration strategies and help you decide when to use each approach.
>
> Let's dive in."

---

## SECTION: Understanding Execution Models
**[Section Duration: 10 minutes]**

### SLIDE 4: The Three Execution Models
**[Duration: 1 minute]**

> "Before we talk about AOT specifically, let's understand the three ways you can run .NET code today.
>
> **Regular .NET** - This is what most of us use. Your code compiles to IL, and the Just-In-Time compiler converts it to native code at runtime.
>
> **ReadyToRun** - A hybrid approach where some code is pre-compiled, but you still have the full .NET runtime.
>
> **NativeAOT** - Full ahead-of-time compilation. No JIT, no CLR at runtime. Just a native binary.
>
> Each has trade-offs, and by the end of this talk, you'll know exactly when to use each one."

---

### SLIDE 5: Regular .NET - Traditional JIT
**[Duration: 1.5 minutes]**

> "Let's look at what happens when a Regular .NET Lambda function starts up.
>
> First, the IL assemblies are loaded. Then - and this is the expensive part - the Common Language Runtime, the CLR, has to initialize. This involves loading the garbage collector, the type system, security infrastructure... it's a lot of work.
>
> Then, every time you call a method for the first time, the JIT compiler has to convert that IL to native code. This happens method by method, on demand.
>
> Eventually, after your code has been running for a while, the tiered compilation kicks in and re-compiles hot paths for better optimization.
>
> The problem? Steps 2 and 3 are SLOW. We're talking seconds, not milliseconds. And in serverless, you pay for every millisecond."

---

### SLIDE 6: Regular .NET - Pros & Cons
**[Duration: 1 minute]**

> "Now, Regular .NET isn't all bad. It has real advantages:
>
> - Maximum flexibility - you can use any .NET feature
> - Full reflection support - important for many libraries
> - Dynamic assembly loading - great for plugins
> - Smallest package size - just IL, not native code
> - Fastest development iteration - quick builds
>
> But the downsides are significant for serverless:
> - Highest cold start time - that 6.7 seconds we saw
> - Unpredictable warm-up - JIT compilation causes jitter
> - Higher memory footprint - the runtime takes space
>
> So when is Regular .NET the right choice? Plugins, rapid prototyping, reflection-heavy applications. But for serverless APIs? We can do better."

---

### SLIDE 7: ReadyToRun - Hybrid Approach
**[Duration: 1 minute]**

> "ReadyToRun, or R2R, is Microsoft's middle-ground solution.
>
> With R2R, your code is pre-compiled to native code at build time, but you ALSO include the original IL. The CLR still needs to initialize, but you skip most JIT compilation on startup.
>
> The key insight here is that R2R ships BOTH IL and native images. This means the package is larger, but startup is faster. And if the runtime encounters something that wasn't pre-compiled - like certain generic instantiations - it can fall back to JIT.
>
> Think of it as 'best effort' pre-compilation with a safety net."

---

### SLIDE 8: ReadyToRun - Pros & Cons
**[Duration: 45 seconds]**

> "R2R gives us about 34% faster startup than Regular .NET. That's significant!
>
> The advantages:
> - Minimal code changes required - often just one line in your csproj
> - Maintains all .NET flexibility
> - JIT fallback means nothing breaks unexpectedly
>
> The downsides:
> - Package is larger because you're shipping both IL and native code
> - You still need the managed runtime
> - Platform-specific builds
>
> R2R is a great stepping stone. If you're not ready for AOT, start here."

---

### SLIDE 9: NativeAOT - Ahead-of-Time
**[Duration: 1.5 minutes]**

> "And now we arrive at NativeAOT. This is where things get exciting.
>
> **[Pause and emphasize]**
>
> With NativeAOT, your application compiles to a single native executable. No IL. No CLR. No JIT. Just pure, optimized machine code.
>
> Look at this startup flow:
> 1. Execute native binary - Instant
> 2. No runtime initialization - Eliminated
> 3. No JIT compilation - Eliminated
> 4. Predictable performance - Consistent
>
> This is revolutionary for .NET. We're talking about a deployment model similar to Go or Rust - a single binary that just runs.
>
> The result? Sub-second cold starts. Predictable performance. Half the memory usage.
>
> **[Let that sink in]**
>
> This changes what's possible with .NET in serverless environments."

---

### SLIDE 10: NativeAOT - Pros & Cons
**[Duration: 1 minute]**

> "Let's be honest about the trade-offs.
>
> The advantages are compelling:
> - 7 times faster cold start
> - 6 times faster warm execution
> - 50% less memory
> - Predictable, consistent performance
> - And here's a big one - you can deploy .NET 9 or 10 TODAY on Lambda, without waiting for AWS
>
> But there are constraints:
> - Reflection has limitations - you can't discover types at runtime
> - No dynamic assembly loading
> - Package is larger than Regular (but contains everything)
> - Build times are 2-5x longer
> - Requires code discipline - certain patterns won't work
>
> The question is: are these trade-offs worth it? For serverless workloads, almost always yes."

---

### SLIDE 11: Startup Flow Comparison
**[Duration: 1 minute]**

> "Let me make this visual.
>
> With Regular .NET, your Lambda goes through: Download, Extract, Initialize CLR, Load IL, JIT compile, then finally Execute. The CLR init and JIT steps are where you lose seconds.
>
> With NativeAOT: Download, Extract, Execute. That's it.
>
> **[Point to diagram]**
>
> We've eliminated the two slowest steps entirely. The binary is ready to run the moment it's loaded.
>
> This is why we see 7x improvement. It's not magic - it's just removing unnecessary work from the critical path."

---

## SECTION: Why NativeAOT Matters
**[Section Duration: 5 minutes]**

### SLIDE 12: The Serverless Challenge
**[Duration: 1.5 minutes]**

> "Let's dig deeper into why this matters specifically for serverless.
>
> When a Lambda cold starts, here's what happens:
> 1. AWS downloads your deployment package from S3 - that's fast
> 2. It extracts the package to the execution environment - also fast
> 3. Then it initializes the .NET runtime - THIS IS SLOW
> 4. Loads and JITs your assemblies - THIS IS ALSO SLOW
> 5. Finally executes your handler - your actual code
>
> **[Emphasize]**
>
> NativeAOT eliminates steps 3 and 4 entirely. Your code goes straight from extraction to execution.
>
> And remember - in Lambda, you're billed for initialization time. Those 6 seconds of cold start? You're paying for them. Multiply that by thousands of cold starts per day, and it adds up fast."

---

### SLIDE 13: Key Benefits Summary
**[Duration: 1.5 minutes]**

> "Let me give you the headline numbers from our benchmarks:
>
> **7x faster cold start** - from 6,680 milliseconds down to under 950. That's the difference between unacceptable and excellent.
>
> **6x faster warm execution** - from 91ms down to 14ms average. Your APIs are snappier.
>
> **50% less memory** - from 93MB down to 42MB. This lets you use smaller, cheaper Lambda configurations.
>
> **73% cost savings** - when you combine faster execution with lower memory, your monthly bill drops dramatically.
>
> **[Pause]**
>
> These aren't theoretical improvements. These are measured results from real Lambda functions doing real work - writing to DynamoDB."

---

### SLIDE 14: Deploy Latest .NET Today
**[Duration: 1 minute]**

> "Here's something that doesn't get talked about enough.
>
> AWS Lambda managed runtimes are always behind. Right now, we have dotnet8. But what about .NET 9? Not available. .NET 10? Not available.
>
> With NativeAOT, you use the 'provided.al2023' custom runtime. Your binary is self-contained - it doesn't need AWS to support your .NET version.
>
> **[This is important]**
>
> This means you can deploy .NET 9 or .NET 10 TODAY. You get access to the latest performance improvements, the latest features, without waiting 6-12 months for AWS to add support.
>
> For teams that want to stay current, this is huge."

---

## SECTION: Performance Results
**[Section Duration: 10 minutes]**

### SLIDE 15: Test Methodology
**[Duration: 1 minute]**

> "Before I show you the numbers, let me explain how we tested.
>
> All tests ran on AWS Lambda. We compared the dotnet8 managed runtime against the provided.al2023 custom runtime for AOT.
>
> Memory allocation: 512MB for Regular and R2R, only 256MB for AOT - because it needs less.
>
> The business logic was identical across all functions: a DynamoDB write operation. This is representative of real-world API work.
>
> For cold starts, we invoked functions after 10 minutes of inactivity to ensure a genuine cold start. For warm performance, we ran 100 rapid invocations.
>
> Same code. Same infrastructure. Just different compilation strategies."

---

### SLIDE 16: Cold Start Comparison
**[Duration: 2 minutes]**

> "Let's look at cold starts first - this is where AOT really shines.
>
> **[Point to chart]**
>
> Regular .NET 8: 6,680 milliseconds. That's nearly 7 seconds. Unacceptable for user-facing APIs.
>
> ReadyToRun brings it down to 4,389 milliseconds. Better - about 34% improvement - but still over 4 seconds.
>
> Now look at AOT:
> - .NET 8 AOT: 1,447ms
> - .NET 9 AOT: 1,006ms - just over one second
> - .NET 10 AOT: 951ms - under one second!
>
> **[Let that sink in]**
>
> From nearly 7 seconds to under 1 second. That's a 7.1x improvement.
>
> And notice how each .NET version improves AOT performance. Microsoft is actively investing in making AOT better. The future is bright."

---

### SLIDE 17: Warm Execution Comparison
**[Duration: 1.5 minutes]**

> "But what about warm execution? Once the function is hot, does AOT still matter?
>
> Yes, it absolutely does.
>
> Regular .NET 8: 91ms average
> ReadyToRun: Actually slightly slower at 99ms - the overhead of mixed execution
>
> AOT .NET 8: 19ms
> AOT .NET 9: 14ms - the fastest!
> AOT .NET 10: 17ms
>
> **[Emphasize]**
>
> That's 6.5x faster for warm execution. Why? No JIT pauses. No tiered compilation. Just optimized native code running at full speed from the first invocation.
>
> For high-volume APIs, this translates directly to throughput and cost savings."

---

### SLIDE 18: Memory Usage
**[Duration: 1 minute]**

> "Memory usage is another area where AOT excels.
>
> Regular and ReadyToRun both hover around 88-96 MB. That's the baseline for having the .NET runtime in memory.
>
> AOT .NET 8: 46-48 MB
> AOT .NET 9: 43-46 MB
> AOT .NET 10: 42-45 MB
>
> **[Point out]**
>
> That's 52% less memory. This matters because Lambda pricing is based on memory allocation AND duration. Lower memory means cheaper execution.
>
> Plus, you can often run AOT Lambdas at 256MB instead of 512MB, further reducing costs."

---

### SLIDE 19: Detailed Results
**[Duration: 1 minute]**

> "Here's the complete picture in one table.
>
> **[Walk through the table]**
>
> Look at the progression:
> - Regular: Slowest everything, highest memory
> - ReadyToRun: 34% better cold start, similar warm and memory
> - AOT .NET 8: Big jump - 4-5x better across the board
> - AOT .NET 9: Best warm performance at 14ms
> - AOT .NET 10: Best cold start and lowest memory
>
> The stars show the winners in each category. Notice how all AOT versions dramatically outperform Regular and R2R."

---

### SLIDE 20: Cost Implications
**[Duration: 1.5 minutes]**

> "Let's talk money. This is often what gets management attention.
>
> At 10 million requests per month - which is modest for a busy API:
>
> Regular .NET: $9.80/month
> ReadyToRun: $10.40/month - actually more expensive because of slower warm execution
> AOT .NET 9: $2.60/month
> AOT .NET 10: $2.70/month
>
> **[Emphasize the savings]**
>
> That's 73% lower cost with AOT!
>
> At scale, this compounds. If you have 10 Lambda functions at 100 million requests each, you're looking at thousands of dollars in monthly savings.
>
> And this doesn't even account for the improved user experience from faster response times. What's the value of not losing customers to slow APIs?"

---

## SECTION: Implementation Deep Dive
**[Section Duration: 10 minutes]**

### SLIDE 22: Project Configuration - Regular
**[Duration: 1 minute]**

> "Let's get practical. How do you actually configure these different modes?
>
> For Regular .NET, this is what most Lambda projects look like:
>
> **[Point to code]**
>
> OutputType is Library - because AWS provides the runtime. TargetFramework is net8.0. We explicitly set PublishAot and PublishReadyToRun to false.
>
> This is the baseline. If your Lambda looks like this today, you have room for improvement."

---

### SLIDE 23: Project Configuration - ReadyToRun
**[Duration: 1 minute]**

> "Enabling ReadyToRun is trivially easy.
>
> **[Point to code]**
>
> Just add `PublishReadyToRun` equals true. That's it. One line.
>
> Optionally, add TrimMode partial to reduce package size by removing unused code.
>
> This is the quickest win you can get. Minimal risk, minimal effort, 34% faster cold starts. If you do nothing else after this talk, add this line to your projects."

---

### SLIDE 24: Project Configuration - NativeAOT
**[Duration: 2 minutes]**

> "NativeAOT requires more configuration, but it's still straightforward.
>
> **[Point to code and highlight key differences]**
>
> First, crucial change: OutputType must be Exe, not Library. You're producing a native executable, not a managed DLL.
>
> PublishAot is true. SelfContained is true - everything is in the binary.
>
> StripSymbols removes debug information to reduce size. TrimMode partial enables IL trimming.
>
> InvariantGlobalization is interesting - it removes culture-specific code, further reducing size. Only use this if you don't need localization.
>
> The key mental shift: you're no longer building a library for the Lambda runtime to host. You're building THE executable."

---

### SLIDE 25: Build Process Comparison
**[Duration: 1.5 minutes]**

> "The build process differs too.
>
> For Regular and R2R, you publish, zip the output folder with all its DLLs, and deploy.
>
> For NativeAOT, after publishing, you need to rename the executable to 'bootstrap'. Lambda's custom runtime looks specifically for a file called 'bootstrap' in your deployment package.
>
> **[Point to code]**
>
> The output is fundamentally different: instead of multiple DLLs, you get a single native binary. That's all you deploy.
>
> Pro tip: use Docker for your AOT builds. The native compilation needs to match the Lambda execution environment - Linux x64. Building on Windows produces Windows binaries. Docker ensures consistency."

---

### SLIDE 26: Package Contents
**[Duration: 1 minute]**

> "Look at the difference in what you're deploying.
>
> **[Point to left side]**
>
> Regular package: 1.37 MB with dozens of files. Your DLL, shared libraries, AWS SDK assemblies, runtime config...
>
> **[Point to right side]**
>
> NativeAOT package: 5.56 MB, but just ONE file - bootstrap. That's your entire application, all dependencies, all runtime code, compiled into a single native executable.
>
> Yes, the package is larger, but deployment is simpler. No dependency hell. No version conflicts. Just one binary."

---

## SECTION: Coding Patterns
**[Section Duration: 10 minutes]**

### SLIDE 29: The Reflection Challenge
**[Duration: 2 minutes]**

> "Now we need to talk about the elephant in the room: reflection.
>
> **[This is important]**
>
> NativeAOT uses static analysis at build time to determine what code to include. The compiler needs to know ALL types that will be used.
>
> But reflection discovers types at RUNTIME. See the problem?
>
> **[Point to problematic patterns]**
>
> These patterns are problematic in AOT:
> - Type.GetType with a string - compiler can't know what type you'll request
> - Activator.CreateInstance - same problem
> - Assembly.Load - definitely won't work, there are no assemblies at runtime
> - And critically: the default JsonSerializer.Serialize uses reflection internally
>
> This last one catches a lot of people. You think your code is reflection-free, but your serialization isn't.
>
> The good news? There are solutions for all of these."

---

### SLIDE 30: JSON Source Generation
**[Duration: 2 minutes]**

> "For JSON serialization, the solution is source generation.
>
> **[Point to 'Don't' example]**
>
> This code uses reflection under the hood. It won't work reliably in AOT.
>
> **[Point to 'Do' example]**
>
> Instead, you create a JsonSerializerContext with the JsonSerializable attribute listing every type you serialize.
>
> The compiler then generates serialization code at build time. No reflection needed at runtime.
>
> **[Emphasize]**
>
> This isn't just for AOT compatibility - it's also FASTER than reflection-based serialization. You get a performance boost even in Regular .NET.
>
> The slightly awkward syntax - passing the context when serializing - is a small price for the benefits."

---

### SLIDE 31: Constructor Injection
**[Duration: 1.5 minutes]**

> "For dependency injection, favor constructor injection over service location.
>
> **[Point to code]**
>
> When you inject dependencies through the constructor, the types are known at compile time. The trimmer and AOT compiler can see the dependency graph.
>
> Avoid patterns like ServiceProvider.GetService with a runtime type. Instead, let the DI container resolve dependencies at startup, then use them through injected interfaces.
>
> This pattern is actually better design anyway - it makes your code more testable and the dependencies more explicit."

---

### SLIDE 32: Explicit Service Registration
**[Duration: 1.5 minutes]**

> "For service registration, avoid assembly scanning.
>
> **[Point to 'Don't' example]**
>
> AddFromAssembly or similar reflection-based registration won't work. The compiler can't know what types the assembly scanning will discover.
>
> **[Point to 'Do' example]**
>
> Instead, register each service explicitly. Yes, it's more verbose. But it's:
> - AOT compatible
> - Faster at startup - no scanning
> - More maintainable - you can see all registrations in one place
> - Easier to debug - no 'magic' registration
>
> I'd argue this is better practice even without AOT."

---

### SLIDE 34: Trimming Warnings
**[Duration: 1.5 minutes]**

> "How do you know if your code has AOT compatibility issues?
>
> Enable the trim analyzer. When you build, you'll get warnings like this:
>
> **[Point to warning]**
>
> IL2026 tells you that Type.GetType can break when trimming. These warnings are your roadmap to AOT compatibility.
>
> **[Emphasize action items]**
>
> Here's what to do:
> 1. Add EnableTrimAnalyzer to your project - this surfaces issues at build time
> 2. Treat these warnings as errors - fix them ALL before deploying
> 3. Use JsonSerializable attributes for any serialization
> 4. Use constructor injection everywhere
>
> If you fix all trim warnings, your code will almost certainly work with AOT."

---

## SECTION: Migration Strategies
**[Section Duration: 5 minutes]**

### SLIDE 36: Migration Path Overview
**[Duration: 1 minute]**

> "Let's talk about how to actually migrate to AOT.
>
> I recommend a four-phase approach:
>
> 1. **Assessment** - Understand your current state
> 2. **Code Preparation** - Fix compatibility issues
> 3. **Pilot** - Test with a non-critical function
> 4. **Rollout** - Gradually migrate the rest
>
> **[Key message]**
>
> Don't try to migrate everything at once. Start small, learn, then expand."

---

### SLIDE 37: Phase 1 - Assessment
**[Duration: 1 minute]**

> "In the assessment phase, enable trim analyzers and build your project.
>
> Look for these blockers:
> - Reflection usage - especially Type.GetType and Activator.CreateInstance
> - Dynamic loading - Assembly.Load patterns
> - Incompatible libraries - some NuGet packages aren't AOT-ready
> - Entity Framework - it has limited AOT support currently
>
> Create a list of everything that needs to change. Don't skip this step - surprises in production are painful."

---

### SLIDE 40: ReadyToRun as Stepping Stone
**[Duration: 1 minute]**

> "If full AOT feels like too big a jump, use ReadyToRun as an intermediate step.
>
> **[Point to code]**
>
> Just these two lines give you 34% faster cold starts with almost no code changes.
>
> More importantly, using TrimMode partial tests whether your code can be trimmed. If trimming works, you're much closer to AOT compatibility.
>
> Think of R2R as training wheels for AOT. Lower risk, still meaningful improvement."

---

## SECTION: When to Use What
**[Section Duration: 5 minutes]**

### SLIDE 41: Quick Decision Guide
**[Duration: 1.5 minutes]**

> "Let me give you a simple decision framework.
>
> **[Walk through each decision]**
>
> Need cold starts under 1 second? AOT.
> High traffic, over 1 million requests per month? AOT - the cost savings justify the effort.
> Budget sensitive? AOT - 73% savings.
>
> But...
>
> Complex reflection requirements? Stick with Regular or R2R.
> Plugin architecture with dynamic loading? Regular only.
> Rapid prototyping phase? Regular - fastest iteration.
> Testing migration readiness? Start with ReadyToRun.
>
> **[Key insight]**
>
> The decision often comes down to: how important are cold starts to your use case?"

---

### SLIDE 42: Use Case Matrix
**[Duration: 1.5 minutes]**

> "Let me be more specific about use cases.
>
> **User-facing APIs** - AOT, absolutely. Your users feel cold starts directly.
>
> **Event processors** - AOT. These often experience frequent cold starts as event volumes fluctuate.
>
> **Scheduled tasks** - AOT. Every execution is essentially a cold start.
>
> **High volume functions** - AOT. The cost savings multiply with volume.
>
> **Plugin systems** - Regular. You need dynamic loading.
>
> **Entity Framework heavy** - Regular or R2R for now. EF isn't fully AOT compatible yet.
>
> **MVPs and prototypes** - Regular. Optimize later when you know what you're building."

---

### SLIDE 44: Limitations Summary
**[Duration: 1 minute]**

> "Let's summarize the limitations in one table.
>
> **[Walk through key rows]**
>
> Reflection: Full in Regular and R2R, Limited in AOT.
> Dynamic loading: Available in Regular and R2R, Not possible in AOT.
> Entity Framework: Full support normally, Partial in AOT.
> Build time: Fast normally, 2-5x slower with AOT.
>
> But look at cold start: Slow, Medium, Fast. That's the payoff.
>
> Know these limitations. Make informed decisions."

---

## SECTION: Conclusion
**[Section Duration: 5 minutes]**

### SLIDE 47: Key Takeaways
**[Duration: 2 minutes]**

> "Let me leave you with seven key takeaways:
>
> **[Go through each point]**
>
> 1. AOT delivers real, measurable gains. 7x cold start, 6x warm, 50% memory. These are production numbers.
>
> 2. You can deploy .NET 9 or 10 TODAY on Lambda. Don't wait for AWS.
>
> 3. AOT requires code discipline. Source generators instead of reflection. Constructor injection instead of service location.
>
> 4. Start preparing NOW. Even if you're not ready for AOT, adopt the patterns. They're good practices anyway.
>
> 5. ReadyToRun is a viable middle ground. 34% improvement with minimal effort.
>
> 6. Measure YOUR workload. Results vary by application. Test before committing.
>
> 7. The future is AOT. Each .NET release improves it. Microsoft is investing heavily here.
>
> **[Pause]**
>
> The question isn't IF you should consider AOT. It's WHEN."

---

### SLIDE 48: Quick Wins to Start Today
**[Duration: 1.5 minutes]**

> "Before I take questions, here's what you can do TODAY, even if you're staying on Regular .NET:
>
> **[Point to code]**
>
> 1. Adopt JSON source generation. It's faster and prepares you for AOT.
>
> 2. Use constructor injection consistently. Better design and AOT-ready.
>
> 3. Enable trim analyzers. Find issues now, not later.
>
> 4. Avoid reflection patterns. Type.GetType, Assembly.Load - find alternatives.
>
> **[Emphasize]**
>
> These patterns make your code better TODAY and make future AOT migration trivial. There's no downside."

---

### SLIDE 49: Resources
**[Duration: 30 seconds]**

> "Here are resources to continue learning:
>
> Microsoft's documentation on Native AOT and System.Text.Json source generation are excellent.
>
> AWS has documentation on .NET Lambda and custom runtimes.
>
> And all the code I showed today is in this repository - you can clone it, run the benchmarks yourself, study the implementations.
>
> I'll share these links after the presentation."

---

### SLIDE 50: Q&A
**[Duration: Variable]**

> "That's the end of my prepared material.
>
> **[Open for questions]**
>
> What questions do you have? Whether it's about the benchmarks, implementation details, migration strategies, or anything else - I'm happy to discuss."

---

### Thank You Slide
**[Duration: 30 seconds]**

> "Thank you all for your attention today.
>
> Remember those numbers: 7x faster cold starts, 6x faster warm execution, 50% less memory, 73% cost savings.
>
> The technology is ready. The tools are mature. The only question is: are YOU ready to go native?
>
> Thank you!"

---

## APPENDIX: Common Q&A Topics

### Q: "What about debugging AOT applications?"
> "Debugging is more challenging because you're working with native code. Use extensive logging. Visual Studio does support native debugging, but it's not as seamless as managed debugging. For Lambda specifically, CloudWatch logs become your best friend."

### Q: "Does AOT work with all NuGet packages?"
> "Not all. Look for packages that explicitly support AOT or have source generators. The AWS SDK for .NET has good AOT support. Entity Framework Core has partial support. Check the package documentation."

### Q: "What about Docker container Lambdas?"
> "AOT works great with container Lambdas! You build your AOT binary in a Docker image based on the Lambda base image. The deployment package is the container image itself."

### Q: "How long do AOT builds take?"
> "Typically 2-5x longer than regular builds. For a typical Lambda function, maybe 30-60 seconds instead of 10-15. CI/CD pipelines need to account for this."

### Q: "Can I mix AOT and Regular functions in the same application?"
> "Yes, you can have different Lambda functions with different compilation strategies. Some AOT for user-facing, some Regular for background processing. Choose the right tool for each job."

---

## PRESENTATION TIPS

### Pacing
- Total duration: 45-60 minutes
- Allow 10-15 minutes for Q&A
- Don't rush the benchmark slides - let numbers sink in

### Audience Engagement
- Ask "who has experienced cold start issues?" early
- Poll on current approaches during decision guide
- Encourage questions throughout

### Demo Opportunities
1. Show building AOT in Docker
2. Compare CloudWatch logs for Regular vs AOT
3. Show package size difference
4. Live deployment if time permits

### Visual Emphasis
- Use the interactive charts (performance-charts.html) for benchmark slides
- Highlight key numbers in tables
- Reference code examples from the actual repository
