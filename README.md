# test
https://cdn.discordapp.com/attachments/1071093321059029095/1575976643879641392/SurvivalBetter-CurseForge.zip?ex=6b0be6e0&is=6b0a9560&hm=c3e3283d27fdf395847a2b6ea941732c200ed0ca8d9f11de401b9d910b6da4f1&

https://cdn.discordapp.com/attachments/991760145799454780/1572987810233716756/BetterSurvival.zip?ex=6b0ce4ce&is=6b0b934e&hm=c08f6aae390ab0f2959713da42d14de0fbfd0b698c695f53f301d3f7e8fb3c37&

https://github.com/ThexXTURBOXx/Luyten/releases
```java
import java.nio.file.Path;
import java.util.function.Predicate;

import org.objectweb.asm.ClassWriter;

import uwu.narumi.deobfuscator.Deobfuscator;
import uwu.narumi.deobfuscator.api.context.DeobfuscatorOptions;

import uwu.narumi.deobfuscator.core.other.composed.general.ComposedGeneralFlowTransformer;
import uwu.narumi.deobfuscator.core.other.composed.general.ComposedGeneralRepairTransformer;
import uwu.narumi.deobfuscator.core.other.composed.general.ComposedPeepholeCleanTransformer;
import uwu.narumi.deobfuscator.core.other.impl.universal.RemapperTransformer;

public class Bootstrap {

    // benennt nur reine I/l/i/1-Namen um, lässt com.sun.jna / org.sqlite usw. in Ruhe
    private static final Predicate<String> OBF_NAME = name -> {
        String simple = name.substring(name.lastIndexOf('/') + 1);
        return simple.matches("[Iil1]+");
    };

    public static void main(String[] args) {
        Deobfuscator.from(
            DeobfuscatorOptions.builder()
                .inputJar(Path.of("work", "ConfigLoader.jar"))
                .outputJar(Path.of("work", "ConfigLoader-deob.jar"))
                .transformers(
                    () -> new ComposedGeneralFlowTransformer(),
                    () -> new ComposedGeneralRepairTransformer(),
                    () -> new ComposedPeepholeCleanTransformer(),
                    () -> new RemapperTransformer(OBF_NAME, OBF_NAME, OBF_NAME)
                )
                .continueOnError()
                .classWriterFlags(ClassWriter.COMPUTE_FRAMES)
                .build()
        ).start();
    }
}
```
