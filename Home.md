feilong core 让Java开发更简便的工具包，让你从大量重复的底层代码中脱身,提高工作效率; 让你的代码更简炼，易写、易读、易于维护
 1527 Commits
 2 Branches
 40 Tags
 0 Releases
 1 Contributors
克隆/下载 master  
文件  挂件
 飞龙 feilong 最后提交于 2天前 . :bookmark:upgrade-version-1.10.3-SNAPSHOT
 src  
飞龙 feilong use <>
 2天前
 .gitignore  
飞龙 feilong add gitignore
 2月前
 LICENSE.txt  
飞龙 feilong add license
 6月前
 README.md  
飞龙 feilong update md
 2天前
 pom.xml  
飞龙 feilong :bookmark:upgrade-version-1.10.3-SNAPSHOT
 2天前
 README.md 3.78 KB
feilong core 让Java开发更简便的工具包
License JDK 1.7jar size 92K javadoc 83%  tests 1458

Reduce development, Release ideas (减少开发,释放思想)
focus on J2SE,是 feilong platform 项目的核心项目

详细的帮助文档 http://feilong-core.mydoc.io/

1.简介:
让你从大量重复的底层代码中脱身,提高工作效率;
让你的代码更简炼，易写、易读、易于维护;
2.feilong-core 优点:


对比1:



对比2:



使用 feilong-core 的理由
有常用的工具类 (如 处理日期的 DateUtil,处理 集合 的 CollectionsUtil 等)
有常用的JAVA常量类 (如日期格式 DatePattern, 时间间隔 TimeInterval 等)
不必要的Exception 转成了RuntimeException,减少不必要的代码
国内中文注释最完善的API
有完善的单元测试
3.一图概述:
one-feilong-core
这里有详细的帮助文档 http://feilong-core.mydoc.io/

4.:dragon: Maven使用配置
feilong-core jar你可以直接在 仓库 浏览

如果你使用 maven, 您可以通过以下方式来配置 pom.xml:

<project>

    ....
    <properties>
        <version.feilong-platform>1.10.2</version.feilong-platform>
        ....
    </properties>

    ....
    <repositories>
        <repository>
            <id>feilong-repository</id>
            <url>https://raw.github.com/venusdrogon/feilong-platform/repository</url>
        </repository>
    </repositories>

    ....
    <dependencies>
        ....
        <dependency>
            <groupId>com.feilong.platform</groupId>
            <artifactId>feilong-core</artifactId>
            <version>${version.feilong-platform}</version>
        </dependency>
        ....
    </dependencies>
    ....
</project>
5. How to install?
有些小伙伴想下载并 自行install 进行研究, 你需要执行以下 4 个步骤:

git clone https://github.com/venusdrogon/feilong-platform.git --depth 1
mvn install -f feilong-platform

git clone https://github.com/venusdrogon/feilong-core.git --depth 1
mvn install -f feilong-core
详细参考 https://github.com/venusdrogon/feilong-core/wiki/install

6.帮助:
帮助文档
Javadoc
Release notes
wiki
Site
7.sonar 扫描
sonar
8.:memo: 说明
基于 Apache2 协议,您可以下载代码用于闭源项目,但每个修改的过的文件必须放置版权说明;
require-jdk-version
dependencies
9.Q&A
9.1 Q1:这是重复造轮子吗?

A: https://github.com/venusdrogon/feilong-core/wiki/Repeat-the-wheel
