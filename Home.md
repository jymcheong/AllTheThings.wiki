## Incorporating Veil-3 C# Reverse_HTTPS source into AllTheThings

Outline of least effort/pain approach.

1.  Assuming installation of Veil-3 is done, use Pure C# Reverse... Stager: 

![](https://github.com/jymcheong/AllTheThings/blob/master/screenshot-2017-05-16-111218.png?raw=true)

2.  Set up the options to generate the payload, default source is eg. **_/usr/share/veil-output/source/payload.cs_**

3.  Add payload.cs into AllTheThings Visual Studio project.

4.  Change it to a public class (right beside namespace).

5.  Change payload.cs static void Main() to public <classname>. Turning it into a constructor.

6.  Change Program.cs, create an object under that class-name (in my case it was that weird YmN.... class-name, remember to add namespace, use auto-complete):

    ![](https://github.com/jymcheong/AllTheThings/blob/master/screenshot-2017-05-16-112104.png?raw=true)

7.  Build the solution, should NOT have errors. Ensure your AllTheThing solution can build in the first place.

8.  Setup Meterpreter Listener to test it

    ![](https://github.com/jymcheong/AllTheThings/blob/master/screenshot-2017-05-16-112613.png?raw=true)

    ![](https://github.com/jymcheong/AllTheThings/blob/master/screenshot-2017-05-16-112732.png?raw=true)