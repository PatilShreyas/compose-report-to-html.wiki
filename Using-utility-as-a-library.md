This utility is also published as a maven artifact on Maven Central so that you can make use of it as you want to use it
(_For example: automation in CI_).

## Add dependency

Declare the following dependencies in the project:

```gradle
repositories {
    mavenCentral()
}

dependencies {
    implementation("dev.shreyaspatil.compose-compiler-report-generator:core:1.0.0-alpha03")
    implementation("dev.shreyaspatil.compose-compiler-report-generator:report-generator:1.0.0-alpha03")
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
        ComposeCompilerReportFiles(
            briefStatisticsJsonFiles = listOf(jsonFile1, jsonFile2),
            detailedStatisticsCsvFiles = listOf(csvFile1, csvFile2),
            composableReportFiles = listOf(composableTxtFile1, composableTxtFile2),
            classesReportFiles = listOf(classesTxtFile1, classesTxtFile2)
        )
    )
)

// Generate HTML (String) 
val html = htmlGenerator.generateHtml()
```