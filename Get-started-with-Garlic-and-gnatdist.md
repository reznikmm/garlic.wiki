Suppose you have [installed garlic and `gnatdist`](https://github.com/reznikmm/garlic/blob/topic/alire/Doc/install_guide.md). Let's create a simple distributed application.

## Create a non-distributed ping program

Our program has 3 compilation units:

* A package specification `pkg.ads`:
```ada
package Pkg is
   pragma Remote_Call_Interface;

   function Ping (Value : Integer) return Integer;
end Pkg;
```

* A package body `pkg.adb`:
```ada
package body Pkg is
   function Ping (Value : Integer) return Integer is
   begin
      return -Value;
   end Ping;
end Pkg;
```

* A main procedure `main.adb`:
```ada
with Ada.Text_IO;
with Pkg;

procedure Main is
begin
   Ada.Text_IO.Put_Line (Pkg.Ping (10)'Image);
end Main;
```

You can build and execute it:
```sh
$ gprbuild main.adb
Compile
   [Ada]          main.adb
   [Ada]          pkg.adb
Bind
   [gprbind]      main.bexch
   [Ada]          main.ali
Link
   [link]         main.adb
$ ./main 
-10
```
## Writing configuration
We need a configuration file to instruct `gnatdist` how to split compilation units between partitions.
Let's name it `config.cfg`:

```
configuration Config is
   Partition_1 : Partition;
   Partition_2 : Partition := (Pkg);
   
   procedure Main is in Partition_1;
end Config;
```

Here we place `Main` into `Partition_1 and `Pkg` into `Partition_2`. Let's build it:

```sh
$ gnatdist config.cfg 
gnatdist: checking configuration consistency
 ------------------------------
 ---- Configuration report ----
 ------------------------------
Configuration :
   Name        : config
   Main        : main
   Starter     : Ada code

Partition partition_1
   Main        : main
   Units       : 
             - main (normal)

Partition partition_2
   Units       : 
             - pkg (rci)

 -------------------------------
gnatdist: building pkg caller stubs from pkg.ads
gnatdist: building pkg receiver stubs from pkg.adb
gnatdist: building partition partition_1
gnatdist: building partition partition_2
gnatdist: generating starter main
```

The program is ready to execute. We start both partitions on `localhost`:
```sh
$ ./main 
Host for "partition_2": localhost
-10
```
