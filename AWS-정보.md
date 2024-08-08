AWS 사용 관련 내용 정리

***
# AWS SDKs and Tools
 * [AWS SDKs and Tools version support](https://docs.aws.amazon.com/ko_kr/sdkref/latest/guide/version-support-matrix.html)

## AWS SDK for JAVA 1.x
 * 호환성 검토 후 1.x -> 2.x 마이그레이션 고려
   * 이 프로젝트의 다른 기존 API 서버 소스와 개발 코드 쉐어 등 호환을 위해 1.x로 개발
 * https://github.com/aws/aws-sdk-java
 * AWS SDK for Java 1.x는 Java 버전 7~17을 지원하지만, 이후 Java 버전을 지원하도록 업데이트 되지 않을 수 있음.
 * 아래 이유로 구동 초반 WARN 로그
 * [announcing-end-of-support-for-aws-sdk-for-java-v1-x-on-december-31-2025](https://aws.amazon.com/ko/blogs/developer/announcing-end-of-support-for-aws-sdk-for-java-v1-x-on-december-31-2025/)

|SDK Lifecycle Phase|Start Date|End Date|Support Level|
|-|-|-|-|
|General Availability|March 25, 2010|July 30, 2024|During this phase, the SDK is fully supported. AWS will provide regular SDK releases that include support for new services, API updates for existing services, as well as bug and security fixes.|
|Maintenance mode|July 31, 2024	|December 30, 2025|AWS will limit SDK releases to address critical bug fixes and security issues only. The SDK will not receive API updates for new or existing services, or be updated to support new regions.|
|End-of-support|December 31, 2025|N/A|The SDK will no longer receive updates or releases. Previously published releases will continue to be available via public package managers and the code will remain on GitHub.|

## AWS SDK for JAVA 2.x
 * https://github.com/aws/aws-sdk-java-v2
 * Java 8, Java 11, Java 17, Java 21 등 장기 지원(LTS) 릴리스에 대한 전적인 지원을 유지

***
# SQS

## AmazonSQS Client on 1.x
 * standard().build() : com.amazonaws.ClientConfiguration로 설정 정보 빌드 됨. ~/.aws/** credentail, config 파일 필요.
 * credentails & config
   * standard().**.build() :.withCredentials(InstanceProfileCredentialsProvider.getInstance()) // when iam role to ec2
   * standard().**.build() :.withCredentials(new EnvironmentVariableCredentialsProvider()) // when environment variable

