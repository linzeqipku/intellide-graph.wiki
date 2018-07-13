# Getting Started

我们将通过一个简单的例子，来演示如何自动地从一个软件项目的相关数据中抽取出一个知识图谱。

1. [环境与数据准备](#preparation)

2. [解析java源代码](#sourcecode)

3. [解析版本控制数据](#cvs)

4. [解析docx文档](#docx)

5. [解析pptx文档](#pptx)

6. [挖掘关联关系](#link)

7. [配置项目信息](#config)

8. [项目启动说明](#start)

## 1. 环境与数据准备
<span id = "preparation"></span>

## 2. 解析java源代码
<span id = "sourcecode"></span>

本系统目前能够支持对java源代码的解析。

```$DATA_DIR$\src```目录中给出了TSR项目的java源代码。运行下面这段程序，对这些java源代码数据进行解析：

```
import cn.edu.pku.sei.intellide.graph.extraction.javacode_to_neo4j.JavaCodeGraphBuilder;

public class Demo {

    public static void main(String[] args){
        GRAPH_DIR_PATH = ... ; // 赋值为 $GRAPH_DIR$
        SRC_DIR_PATH = ... ; // 赋值为 $DATA_DIR$/src
        JavaCodeGraphBuilder.process(GRAPH_DIR_PATH, SRC_DIR_PATH);
    }

}
```

这段程序对```$DATA_DIR$/src```目录中的java源代码数据完成了解析，并将解析结果存储到了位于```$GRAPH_DIR$```目录的neo4j图数据库中。

* 使用neo4j图数据库系统提供的可视化界面查看```$GRAPH_DIR$```目录中的图数据：

    1. 将```$GRAPH_DIR$```目录复制到```neo4j-community-3.3.4/data/databases```目录中，并将复制后的目录重命名为graphdb；

    2. 运行 ```neo4j-community-3.3.4/bin/neo4j.bat console``` (windows) / ```neo4j-community-3.3.4/bin/neo4j console``` (linux/osX)；

    3. 访问```http://localhost:7474```。

* 补充说明：

    1. 所有```.java```文件必须是可以通过编译的；

    2. ```$GRAPH_DIR$```目录及其子目录中的所有非```.java```文件都会被系统自动忽略；

    3. ```.java```文件可以放在```$GRAPH_DIR$```目录或其任意子目录中，不一定非要按照java package路径存放。

## 3. 解析版本控制数据
<span id = "cvs"></span>

本系统目前能够支持对git版本控制数据的解析。

TSR项目在开发时采用的是SVN版本控制系统，其SVN地址为：```http://dev.sei.pku.edu.cn/svn/TSR/TSR/```。

为了解析TSR项目的版本控制数据，需要先将SVN版本库迁移为git版本库。
在这个示例里面，我们直接使用迁移完成后的git版本库数据：```$DATA_DIR$/git```。
这一数据是通过运行如下命令得到的：

```git svn clone http://dev.sei.pku.edu.cn/svn/TSR/TSR/```

运行下面这段程序，对这一git版本库数据进行解析：

```
import cn.edu.pku.sei.intellide.graph.extraction.git_to_neo4j.GitGraphBuilder;

public class Demo {

    public static void main(String[] args){
        GRAPH_DIR_PATH = ... ; // 赋值为 $GRAPH_DIR$
        GIT_DIR_PATH = ... ; // 赋值为 $DATA_DIR$/git/.git
        GitGraphBuilder.process(GRAPH_DIR_PATH, SRC_DIR_PATH);
    }

}
```

这段程序对```$DATA_DIR$/git/.git```目录中的git版本控制数据完成了解析，并将解析结果存储到了位于```$GRAPH_DIR$```目录的neo4j图数据库中。
目前，```$GRAPH_DIR$```中即有之前从java源代码中解析出来的知识，也有我们在这一步新加入的从git版本库中解析出来的知识。

* 补充说明：

    1. 需要注意的是，```GIT_DIR_PATH```的赋值不是git clone后得到的项目目录（```$DATA_DIR$/git```），而应该是其中的```.git```目录（```$DATA_DIR$/git/.git```）。

## 4. 解析docx文档
<span id = "docx"></span>

把docx文档转成html格式
运行```docx_to_html.py```脚本，将docx文档转化成html格式
```
    import mammoth
    from zipfile import BadZipFile
    import os

    path='...'   # 赋值为 $DATA_DIR$\docx 文档路径
    html_path='...'  # 赋值为 $DATA_DIR\html html格式文件保存路径 

    def gci(filepath):
	    files = os.listdir(filepath)
	    for fi in files:
		    fi_d = os.path.join(filepath,fi)			
		    if os.path.isdir(fi_d):
			    gci(fi_d)					 
		    else:
			    parse(os.path.join(filepath,fi_d))

    def parse(filepath):
	    if filepath.endswith('.docx') and not '~$' in filepath:
		    docx_file=open(filepath, "rb")
		    print(filepath)
		    try:
			    result = mammoth.convert_to_html(docx_file)
			    docx_file.close()
			    html = result.value
			    html_file_name=os.path.abspath(html_path)+filepath[len(os.path.abspath(path)):-5]+'.html'
			    if not os.path.exists(os.path.dirname(html_file_name)):
				    os.makedirs(os.path.dirname(html_file_name))
			    html_file=open(html_file_name, "w", encoding="utf8")
			    html_file.write(html)
			    html_file.close()
		    except BadZipFile:
			    print('    BadZipFile...')

    gci(path)
```
解析转换后的docx文档

```$DATA_DIR$\html```目录中给出了上一步骤生成的html格式文件。运行下面这段程序，对这些html格式文档数据进行解析：
```
   import cn.edu.pku.sei.intellide.graph.extraction.docx_to_neo4j.DocxGraphBuilder;

    public class Demo {

        public static void main(String[] args){
            GRAPH_DIR_PATH = ... ; // 赋值为 $GRAPH_DIR$
            HTML_DIR_PATH = ... ; // 赋值为 $DATA_DIR$/html
            DocxGraphBuilder.process(GRAPH_DIR_PATH, HTML_DIR_PATH);
        }

    }
```
这段程序对```$DATA_DIR$/docx```目录中的文档数据完成了解析，并将解析结果存储到了位于```$GRAPH_DIR$```目录的neo4j图数据库中。
* 补充说明
  1. word文档格式必须是docx文件类型
  2. word文档必须含有完整的目录章节标题等规范信息
  3. 可以根据文档的特有的文本模式特性，开发进一步的解析策略以达到更好的解析效果

## 5. 解析pptx文档
<span id = "pptx"></span>

本系统目前能够支持对pptx格式文件的解析。

```$DATA_DIR$\pptx```目录中给出了TSR项目的pptx文件。运行下面这段程序，对这些pptx文件数据进行解析：
```
import cn.edu.pku.sei.intellide.graph.extraction.pptx_to_neo4j;

public class Demo{
    public static void main(String[] args){
         GRAPH_DIR_PATH = ... ; // 赋值为 $GRAPH_DIR$
         PPTX_DIR_PATH = ... ;//赋值为$DATA_DIR$
         PptxGraphBuilder.process(GRAPH_DIR_PATH,PPTX_DIR_PATH);
}
```

## 6. 挖掘关联关系
<span id = "link"></span>

完成上述各类型数据解析后，生成的图数据库位于```$GRAPH_DIR$```目录下，运行下面这段程序对不同类型知识实体建立关联关系：
```
import cn.edu.pku.sei.intellide.graph.extraction.code_mention_detector.CodeMentionDetector;
import cn.edu.pku.sei.intellide.graph.extraction.code_tokenizer.CodeTokenizer;

public class Demo{
    public static void main(String[] args){
         GRAPH_DIR_PATH = ... ; // 赋值为 $GRAPH_DIR$
         CodeTokenizer.process(GRAPH_DIR_PATH);
         CodeMentionDetector.process(GRAPH_DIR_PATH);
}
```
* 补充说明
  1. ```$GRAPH_DIR$```目录下的图数据库必须包含解析成功的Java源代码数据；
  2. 必须先执行```CodeTokenizer.process()```，然后执行```CodeMentionDetector.process()```
  3. 完成关联关系建立后，图数据库生成工作全部完成

## 7. 配置项目信息
<span id = "config></span>

经过上述1-6步骤的数据解析以及关联关系建立，完成图数据库生成。中文项目的图数据的文件命名规范为```Graph-项目名-chinese```
配置```resources```目录下的```application.properties```文件路径信息
```
graphDir = $Graph-DIR-PATH$//Graph- 
dataDir= $CACHE-DIR-PATH$//tmp
```
```$Graph-DIR-PATH$```为本地对应的图数据路径，```$CACHE-DIR-PATH$```为任意指定的文件缓存路径

在```resources```目录下的```project-final.json```文件下加入新生成的项目信息，配置对应的json数据段
```
{
   "name":"项目名",
   "description":"项目描述"
}
```
* 补充说明
  1. ```project-final.json```文件里面的项目名需要和```Graph-项目名-chinese```保持一致
  2. 为区分中英文开发的项目，中文项目的图数据库文件命名规范为```Graph-项目名-chinese```

## 8. 项目启动说明
<span id = "start"></span>

后台启动的类为```SnowView,java```，运行下面这段程序，启动后台程序:
```
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class SnowView {

    public static void main(String[] args) {
        SpringApplication.run(SnowView.class, args);
    }

}
```
前端程序snowview-intellide-graph的项目地址[https://github.com/woooking/snowview/tree/intellide-graph](https://github.com/woooking/snowview/tree/intellide-graph)

将前端代码的配置文件```src/config.ts```里的ip地址信息更改为对应的运行后台程序的ip地址

使用```npm install```和```npm start```命令启动前端，浏览器访问前端的URL为：```http://ip:3000```

* 补充说明
  1. 请选择chrome、firefox等浏览器，不支持ie浏览器
  2. 访问前端的URL为启动前端项目的机器的ip地址和3000接口



