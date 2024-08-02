#!groovy<br/>
@Library('JenkinsPipeline@feature/MultiHost') _<br/>
gradleBuild(<br/>
    agent: "Docker_BASE_SMALL_Prod_New",<br/>
    BuildJDK:    "jdk-17.0.6+10",<br/>
    BuildGradle: "./gradlew",<br/>
    BuildFile:   "build.gradle",<br/>
    ArchiveList: "build/libs/*",<br/>
    BDProject: "CS",<br/>
    blackduckParams: "--detect.detector.search.depth=4",<br/>
    parameters: "-Djib.httpTimeout=90000",<br/>
    tasks: "clean build jib helmPush",<br/>
    junitTestResults: "*/build/test-results/*.xml, */build/test-results/*/*.xml",<br/>
    NumToKeep: "30",<br/>
    DaysToKeep: "30",<br/>
    EmailList: "shailesh.turia@changehealthcare.com"<br/>
)<br/>