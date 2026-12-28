# Reuse the upstream toolchain and codecs, replacing its static libass before
# build.sh links FFmpeg. The regular makeimage.sh path uses the same recipe.
ARG FFMPEG_TARGET=win64
FROM ghcr.io/ffmpeg-builds/ffmpeg-builds/${FFMPEG_TARGET}-gpl-9.1:latest
ARG FFMPEG_TARGET

# 基础镜像里的 FreeType 没开 libpng（FT_CONFIG_OPTION_USE_PNG 未定义），
# CBDT 彩色位图（PNG 压缩）会加载失败；这里带 --with-png=yes 重建 FreeType，
# 再重建 libass。
RUN --mount=src=scripts.d/45-fonts/50-freetype.sh,dst=/stage.sh \
    bash -e -c ' \
        test "$TARGET" = "$FFMPEG_TARGET"; \
        source /stage.sh; \
        git-mini-clone "$SCRIPT_REPO" "$SCRIPT_COMMIT" /src-freetype; \
        cd /src-freetype; \
        ffbuild_dockerbuild; \
        test -s "$FFBUILD_DESTPREFIX/lib/libfreetype.a"; \
        cp -a "$FFBUILD_DESTPREFIX/." "$FFBUILD_PREFIX/"; \
        cd / && rm -rf /src-freetype "$FFBUILD_DESTPREFIX"'

RUN --mount=src=scripts.d/50-libass.sh,dst=/stage.sh \
    --mount=src=patches/libass,dst=/patches \
    bash -e -c ' \
        test "$TARGET" = "$FFMPEG_TARGET"; \
        source /stage.sh; \
        git-mini-clone "$SCRIPT_REPO" "$SCRIPT_COMMIT" /src-libass; \
        cd /src-libass; \
        ffbuild_dockerbuild; \
        test -s "$FFBUILD_DESTPREFIX/lib/libass.a"; \
        cp -a "$FFBUILD_DESTPREFIX/." "$FFBUILD_PREFIX/"; \
        cd / && rm -rf /src-libass "$FFBUILD_DESTPREFIX"'
