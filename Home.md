##### Table of Contents  
<a href="#intro">Intro</a>
<br>
<a href="#whatyouneed">What You'll Need</a>
<br>
<a href="#components">Unity Performance Benchmark Components</a>

---
<a name="intro"></a>
# Intro
<a href="https://github.com/Unity-Technologies/PerformanceBenchmarkReporter/blob/2018.2/UnityPerformanceBenchmarkReport.png"><img align="right" alt="Unity Performance Benchmark Report" src="https://github.com/Unity-Technologies/PerformanceBenchmarkReporter/blob/2018.2/UnityPerformanceBenchmarkReport.png" width="60%"></a>The Unity Performance Benchmark Reporter enables the comparison of performance metric baselines and subsequent performance metrics (as generated using the  <a href="https://docs.unity3d.com/Manual/testing-editortestsrunner.html">Unity Test Runner</a> with the [Unity Performance Testing Extension](https://github.com/Unity-Technologies/XRAutomatedTests/wiki/Unity-Performance-Testing-Extension-for-Unity-Test-Runner)) in an html report utilizing graphical visualizations.

Unity Partners and Developers that want to establish performance metric baselines prior to changing their game, code, SDK, driver, etc, can leverage this reporter along with the  <a href="https://docs.unity3d.com/Manual/testing-editortestsrunner.html">Unity Test Runner</a> framework and the [Unity Performance Testing Extension](https://github.com/Unity-Technologies/XRAutomatedTests/wiki/Unity-Performance-Testing-Extension-for-Unity-Test-Runner). As changes are made in your code during development, you can gather these performance metrics iteratively with performance tests and compare the results against the baseline with the Unity Performance Benchmark Reporter to help detect performance regressions (or improvements!) introduced by the changes.

<a name="whatyouneed"></a>
# What You'll Need
Here are the tools you'll need to start running Unity performance tests, collecting metrics, establishing one or more performance metric baselines, and running subsequent performance tests to compare them as you make changes to your code.

**1. Unity Installation**  - version 2018.1 and forward is supported by the Unity Performance Test Extension. This needs to be configured for build and deployment for the platform, SDKs, development environment, etc.

**2. Performance Tests** written in the  <a href="https://docs.unity3d.com/Manual/testing-editortestsrunner.html">Unity Test Runner</a> framework using the [Unity Performance Testing Extension](https://github.com/Unity-Technologies/XRAutomatedTests/wiki/Unity-Performance-Testing-Extension-for-Unity-Test-Runner) package. 
 
 The [XRAutomatedTests](https://github.com/Unity-Technologies/XRAutomatedTests) project contains a sample performance benchmark Unity project in the `PerformanceTests/UnityPerformanceBenchmark` subdirectory. [Download the latest released](https://github.com/Unity-Technologies/XRAutomatedTests/releases) sample project from the branch/release that corresponds to the major/minor version of Unity you'll be testing against (currently 2018.1 and forward is supported).
 
 This sample project uses the  <a href="https://docs.unity3d.com/Manual/testing-editortestsrunner.html">Unity Test Runner</a> framework and the [Unity Performance Testing Extension](https://github.com/Unity-Technologies/XRAutomatedTests/wiki/Unity-Performance-Testing-Extension-for-Unity-Test-Runner). Feel free to start with this project, or use it to inspire your own performance test for your specific context.

**3. Unity Performance Benchmark Reporter**  

 That's the GitHib repo you're on right now. [Download the latest release](https://github.com/Unity-Technologies/PerformanceBenchmarkReporter/releases) (or clone and build the source if you desire) from the branch/release that corresponds to the major/minor version of Unity you'll be testing against (currently 2018.1 and forward is supported).

<a name="components"></a>
# Unity Performance Benchmark Components
The image below illustrates the components used to run performance tests and collect metrics with the  <a href="https://docs.unity3d.com/Manual/testing-editortestsrunner.html">Unity Test Runner</a> framework and Performance Testing Extension, then establish baseline performance metrics against subsequent metric collection.

![Unity Performance Benchmark Components](https://github.com/Unity-Technologies/PerformanceBenchmarkReporter/blob/2018.2/UnityPerformanceBenchmarkComponents.png)