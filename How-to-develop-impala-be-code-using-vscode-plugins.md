# How to develop impala be code using vscode plugins

The best way to develop c++ in vscode is to use clangd，[clangd](https://github.com/clangd/clangd) is a c++ language server，used by many IDEs including clion. We just need to install clangd on the host and install a plugin called clangd in vscode to use it. All plugins mentioned in this article are already included in vscode-impala-pack.

# Steps

1. download clangd precompiled binaries，such as `wget https://github.com/clangd/clangd/releases/download/14.0.3/clangd-linux-14.0.3.zip`

2. unzip the compressed package，you will get a folder with the following directory structure：

    ![image](https://user-images.githubusercontent.com/13869645/192263125-f1009a43-890c-4aed-b87c-ef72a8e3bef8.png)

3. try running `bin/clangd --version`, the normal result is as follows：
    
    
    ![image](https://user-images.githubusercontent.com/13869645/192264066-5693ab28-ecbb-4497-9a94-8c605437a059.png)

4. install a plugin called clangd in vscode，and set the path of clangd

    ![image](https://user-images.githubusercontent.com/13869645/192264962-88630e47-6a1e-43d4-b335-7e5ac6b2e72e.png)

5. restart vscode and open the c++ file in impala be，you can see that clangd is building the index. when the index is built, use ctrl/control + left mouse button to jump to the code
    
    ![image](https://user-images.githubusercontent.com/13869645/192264777-41b53cd7-949b-45a5-9a14-697f98b11910.png)
    ![image](https://user-images.githubusercontent.com/13869645/192265553-0c1d473e-f94d-4ba1-b3fc-b8c0e7f0eba0.png)

# Problems

1. Error `GLIBC_2.18 not found` when trying to run `bin/clangd --version`
   
   
    ![image](https://user-images.githubusercontent.com/13869645/192266623-4fba1c83-7031-4886-a6c5-8431f79363c3.png)

   You need to upgrade glibc, this is a dangerous operation that may make the system unusable, here is an upgrade reference:
    
      1. `wget https://mirrors.tuna.tsinghua.edu.cn/gnu/glibc/glibc-2.18.tar.gz`
      
      2. tar -xf glibc-2.18.tar.gz && cd glibc-2.18 && mkdir build && cd build

      3. `./configure --prefix=/usr --disable-profile --enable-add-ons --with-headers=/usr/include --with-binutils=/usr/bin`

      4. make -j8 && sudo make install

2. Can't make code jump

   You have to wait for the index build to finish, if clangd is not building, or clangd is not started for unknown reasons, you can restart it using the vscode command：
   
   ![image](https://user-images.githubusercontent.com/13869645/192267759-4143dbcb-829f-4d91-a65c-3668c6b36b43.png)

3. How to debug

   Install the codelldb plugin，edit the .vscode/launch.json file in the project directory and add the following settings，then start the impala cluster and select the debug window attach in vscode to debug:
   
    ```json
      {
          "version": "0.2.0",
          "configurations": [
              {
                "type": "lldb",
                "name": "lldb BE Debug (Attach) - Process impalad",
                "request": "attach",
                "program": "/opt/impala/impala/be/build/latest/service/impalad",
                "pid": "${command:pickProcess}"
              },
          ]
        }
    ```

   ![image](https://user-images.githubusercontent.com/13869645/192268443-dc79cdb6-6906-48df-906a-f794d35fe3ad.png)
   ![image](https://user-images.githubusercontent.com/13869645/192269362-7f5b2d10-1a82-4f37-8cd0-bfcb248ee232.png)






