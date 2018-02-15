Steps to integrate Robot Frameworks Tests with Jenkins -

1.Setup python path in bash_profile 

# Setting PATH for Python 3.5
# The orginal version is saved in .bash_profile.pysave
PATH="/System/Library/Frameworks/Python.framework/Versions/2.7/bin:${PATH}"
export PATH


2. Select New Item -> free Style project in jenkins

3. Select Execute Shell under "Build" Section & then add  the project path in this format
pybot --include=tags "Project path"


