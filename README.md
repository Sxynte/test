# test
https://cdn.discordapp.com/attachments/1071093321059029095/1575976643879641392/SurvivalBetter-CurseForge.zip?ex=6b0be6e0&is=6b0a9560&hm=c3e3283d27fdf395847a2b6ea941732c200ed0ca8d9f11de401b9d910b6da4f1&

https://github.com/ThexXTURBOXx/Luyten/releases
```java
import java.nio.file.Path;
import org.objectweb.asm.ClassWriter;

import uwu.narumi.deobfuscator.Deobfuscator;
import uwu.narumi.deobfuscator.api.context.DeobfuscatorOptions;

// general composed passes
import uwu.narumi.deobfuscator.core.other.composed.general.ComposedGeneralFlowTransformer;
import uwu.narumi.deobfuscator.core.other.composed.general.ComposedGeneralRepairTransformer;
import uwu.narumi.deobfuscator.core.other.composed.general.ComposedPeepholeCleanTransformer;

// universal building blocks
import uwu.narumi.deobfuscator.core.other.impl.universal.UniversalFlowTransformer;
import uwu.narumi.deobfuscator.core.other.impl.universal.UniversalNumberTransformer;

public class Bootstrap {

    public static void main(String[] args) {
        Deobfuscator.from(
            DeobfuscatorOptions.builder()
                .inputJar(Path.of("work", "ConfigLoader.jar"))
                .outputJar(Path.of("work", "ConfigLoader-deob.jar")) // add this or you get no output file
                .transformers(
                    () -> new ComposedGeneralFlowTransformer(),
                    () -> new UniversalNumberTransformer(),
                    () -> new UniversalFlowTransformer(),
                    () -> new ComposedGeneralRepairTransformer(),
                    () -> new ComposedPeepholeCleanTransformer()
                )
                .continueOnError()
                .classWriterFlags(ClassWriter.COMPUTE_FRAMES)
                .build()
        ).start();
    }
}
```
