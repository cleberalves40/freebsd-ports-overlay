PORTNAME=	freebsd-bootsplash
DISTVERSIONPREFIX=	v
DISTVERSION=	0.8.2
CATEGORIES=	sysutils

MAINTAINER=	cleber@bsd.com.br
COMMENT=	Userspace boot splash agent for FreeBSD (DRM/vt, rc progress)
WWW=		https://github.com/cleberalves40/freebsd-bootsplash

LICENSE=	BSD2CLAUSE
LICENSE_FILE=	${WRKSRC}/LICENSE

LIB_DEPENDS=	libSDL2.so:devel/sdl20 \
		libSDL2_image.so:graphics/sdl2_image \
		libSDL2_ttf.so:graphics/sdl2_ttf
RUN_DEPENDS=	${LOCALBASE}/share/fonts/dejavu/DejaVuSans.ttf:x11-fonts/dejavu

USES=		localbase:ldflags
USE_GITHUB=	yes
GH_ACCOUNT=	cleberalves40

# GitHub archive for tag v0.8.2 unpacks as freebsd-bootsplash-0.8.2/
WRKSRC=		${WRKDIR}/${PORTNAME}-${DISTVERSION}

SUB_FILES=	pkg-message

# Keep sample rc.conf.d with enable=NO; do not touch loader quiet PNG.
INSTALL_ENV=	HOME=/nonexistent

# Project Makefile prefers /usr/bin/clang (avoid Linuxulator cc).
do-build:
	${MAKE_CMD} -C ${WRKSRC} CC="/usr/bin/clang" PREFIX="${PREFIX}" all

do-install:
	cd ${WRKSRC} && ${SETENV} ${INSTALL_ENV} ${SH} \
		./tools/install-dropins.sh --prefix ${PREFIX} \
		--destdir ${STAGEDIR}

.include <bsd.port.mk>
