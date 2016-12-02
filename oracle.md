# redhat6.5

#   install package

    cat <<END | xargs yum install -y 
    binutils.x86_64
    compat-libcap1.x86_64
    compat-libstdc++-33.x86_64
    compat-libstdc++-33.i686
    gcc.x86_64
    gcc-c++.x86_64
    glibc.i686
    glibc.x86_64
    glibc-devel.x86_64
    glibc-devel.i686
    ksh
    libgcc.i686
    libgcc.x86_64
    libstdc++.x86_64
    libstdc++.i686
    libstdc++-devel.x86_64
    libstdc++-devel.i686
    libaio.x86_64
    libaio.i686
    libaio-devel.x86_64
    libaio-devel.i686
    libXext.x86_64
    libXext.i686
    libXtst.x86_64
    libXtst.i686
    libX11.x86_64
    libX11.i686
    libXau.x86_64
    libXau.i686
    libxcb.x86_64
    libxcb.i686
    libXi.x86_64
    libXi.i686
    make.x86_64
    END

#   create groups

    groupadd oinstall
    groupadd dba
    groupadd oper
    groupadd asmdba
    groupadd asmadmin
    groupadd asmoper

#   create users

    useradd -g oinstall -G dba,oper -m oracle
    useradd -g oinstall -G dba,asmadmin,asmdba grid
    
#   ulimit

