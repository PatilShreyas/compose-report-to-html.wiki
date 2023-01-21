This utility is also published as a maven artifact on Maven Central so that you can make use of it as you want to use it
(_For example: automation in CI_).

## Add dependency

Declare the following dependencies in the project:

```gradle
repositories {
    mavenCentral()
}

dependencies {
    implementation("dev.shreyaspatil.compose-compiler-report-generator:core:1.0.0-alpha02")
    implementation("dev.shreyaspatil.compose-compiler-report-generator:report-generator:1.0.0-alpha02")
}
```

Refer to the latest release on [GitHub Releases](https://github.com/PatilShreyas/compose-report-to-html/releases) or maven central: [![Install](https://img.shields.io/maven-central/v/dev.shreyaspatil.compose-compiler-report-generator/core?label=Maven%20Central&logo=android&style=flat-square)](https://search.maven.org/search?q=g:dev.shreyaspatil.compose-compiler-report-generator)

## Usage

```kt
// Create a report specification with application name
val reportSpec = ReportSpec("Your Application Name")

// Provide metric files to generator
val htmlGenerator = HtmlReportGenerator(
    reportSpec = reportSpec,
    metricsProvider = ComposeCompilerMetricsProvider(
        briefStatisticsJsonFilePath = "path/to/stats/json/file",
        detailedStatisticsJsonFilePath = "path/to/detailed/stats/json/file",
        composableReportFilePath = "path/to/composable/report/file",
        classesReportFilePath = "path/to/class/report/file"
    )
)

// Generate HTML (String) 
val html = htmlGenerator.generateHtml()
```