
This is a shell tool that can help you submit and release your code to github automatically. 
1、使用步骤：
（1）首先你需要配置你的podspec文件，修改如下：

  def self.smart_version
    tag = `git describe --abbrev=0 --tags 2>/dev/null`.strip
    if $?.success? then tag else "0.0.1" end
  end
  s.version          = smart_version

（2）修改这个脚本Github_Submit_Helper.sh，编辑最后的配置如下：

`pod trunk push 'your pod name'.podspec --allow-warnings
#例如:
#pod trunk push MDStatePageKit.podspec --allow-warnings`
在这里配置你自己的pod名字即可；

里面也有个template.podspec模版；

2、Github_Submit_Helper.sh的作用：
（1）封装了基本的代码提交步骤，适合简单的代码提交场景；
（2）自动升级并递加tag的功能，但是第一个tag你需要自己打（待完善）；
（3）自动发布到github；
后续还会继续完善，欢迎提意见；

