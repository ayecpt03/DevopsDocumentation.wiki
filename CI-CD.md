#!groovy
@Library('JenkinsPipeline@feature/MultiHost') _
gradleBuild(
    agent: "Docker_BASE_SMALL_Prod_New",
    BuildJDK:    "jdk-17.0.6+10",
    BuildGradle: "./gradlew",
    BuildFile:   "build.gradle",
    ArchiveList: "build/libs/*",
    BDProject: "CS",
    blackduckParams: "--detect.detector.search.depth=4",
    parameters: "-Djib.httpTimeout=90000",
    tasks: "clean build jib helmPush",
    junitTestResults: "*/build/test-results/*.xml, */build/test-results/*/*.xml",
    NumToKeep: "30",
    DaysToKeep: "30",
    EmailList: "shailesh.turia@changehealthcare.com"
)