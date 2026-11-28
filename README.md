# test
https://cdn.discordapp.com/attachments/1071093321059029095/1575976643879641392/SurvivalBetter-CurseForge.zip?ex=6b0be6e0&is=6b0a9560&hm=c3e3283d27fdf395847a2b6ea941732c200ed0ca8d9f11de401b9d910b6da4f1&

https://github.com/ThexXTURBOXx/Luyten/releases
```java
import java.nio.file.Path;
import java.util.function.Predicate;

import org.objectweb.asm.ClassWriter;

import uwu.narumi.deobfuscator.Deobfuscator;
import uwu.narumi.deobfuscator.api.context.DeobfuscatorOptions;

// obfuscator-specific chains (enable ONE per run)
import uwu.narumi.deobfuscator.core.other.composed.ComposedSkidTransformer;
import uwu.narumi.deobfuscator.core.other.composed.ComposedBranchlockTransformer;
import uwu.narumi.deobfuscator.core.other.composed.ComposedZelixTransformer;

// general passes
import uwu.narumi.deobfuscator.core.other.composed.general.ComposedGeneralFlowTransformer;
import uwu.narumi.deobfuscator.core.other.composed.general.ComposedGeneralRepairTransformer;
import uwu.narumi.deobfuscator.core.other.composed.general.ComposedPeepholeCleanTransformer;

// universal
import uwu.narumi.deobfuscator.core.other.impl.universal.RemapperTransformer;

public class Bootstrap {

    // only rename obfuscated I/l/i/1 names, leave com.sun.jna / org.sqlite etc. alone
    private static final Predicate<String> OBF_NAME = name -> {
        String simple = name.substring(name.lastIndexOf('/') + 1);
        return simple.matches("[Iil1]+");
    };

    public static void main(String[] args) {
        Deobfuscator.from(
            DeobfuscatorOptions.builder()
                // always feed the ORIGINAL jar, not a previous output
                .inputJar(Path.of("work", "ConfigLoader.jar"))
                .outputJar(Path.of("work", "ConfigLoader-deob.jar"))
                .transformers(
                    // 1) obfuscator-specific decryption: try one per run, check the log for change counts
                    () -> new ComposedSkidTransformer(),
                    // () -> new ComposedBranchlockTransformer(),
                    // () -> new ComposedZelixTransformer(),

                    // 2) generic flow + repair + cleanup
                    () -> new ComposedGeneralFlowTransformer(),
                    () -> new ComposedGeneralRepairTransformer(),
                    () -> new ComposedPeepholeCleanTransformer(),

                    // 3) readable names, ALWAYS last (keys use Class.getName().hashCode())
                    () -> new RemapperTransformer(OBF_NAME, OBF_NAME, OBF_NAME)
                )
                .continueOnError()
                .classWriterFlags(ClassWriter.COMPUTE_FRAMES)
                .build()
        ).start();
    }
}
```
