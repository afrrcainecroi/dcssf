GUILE_INCLUDES ?= /usr/include/guile/3.0
GUILE_LIBS ?= guile-3.0
GUILE_LIBS_DIR ?=
MTFA_GUILE_ROOT ?=
MTFA_LIB_DIR ?= ../mtfa_libraries
VA_SOURCE_DIR ?= ../va
SHARED_INCLUDE_DIR ?= /usr/local/include
SHARED_LIB_DIR ?= /usr/local/lib
MYSQL_INCLUDE_DIR ?= /usr/include/mysql
EIGEN_INCLUDE_DIR ?= /usr/include/eigen3
PHTREE_INCLUDE_DIR ?=
PHTREE_LIB_DIR ?=
ONVIF_INCLUDE_DIR ?=
ONVIF_LIB_DIR ?=
LIBINTERPOLATE_INCLUDE_DIR ?=
LIBINTERPOLATE_SOURCE_DIR ?=
GSOAP_PREFIX ?= /usr
OPENCV_INCLUDE_DIR ?= /usr/local/include/opencv4
CUDA_INCLUDE_DIR ?= /usr/local/cuda/include
CUDA_LIB_DIR ?= /usr/local/cuda/lib64
ZED_INCLUDE_DIR ?= /usr/local/zed/include
ZED_LIB_DIR ?= /usr/local/zed/lib
OPTIONAL_INCLUDE_DIRS = $(if $(PHTREE_INCLUDE_DIR),-I$(PHTREE_INCLUDE_DIR)) $(if $(ONVIF_INCLUDE_DIR),-I$(ONVIF_INCLUDE_DIR)) $(if $(LIBINTERPOLATE_INCLUDE_DIR),-I$(LIBINTERPOLATE_INCLUDE_DIR)) $(if $(LIBINTERPOLATE_SOURCE_DIR),-I$(LIBINTERPOLATE_SOURCE_DIR))
OPTIONAL_LIB_DIRS = $(if $(PHTREE_LIB_DIR),-L$(PHTREE_LIB_DIR)) $(if $(ONVIF_LIB_DIR),-L$(ONVIF_LIB_DIR))
OTHER_INCLUDES = -I$(SHARED_INCLUDE_DIR) -I$(MYSQL_INCLUDE_DIR) $(OPTIONAL_INCLUDE_DIRS)
OTHER_LIBS = -L$(SHARED_LIB_DIR) $(OPTIONAL_LIB_DIRS)
INCLUDES = $(OTHER_INCLUDES) -I$(MTFA_LIB_DIR) -I$(VA_SOURCE_DIR) -I. -I$(GUILE_INCLUDES) -I$(EIGEN_INCLUDE_DIR)
LIBS = -L$(MTFA_LIB_DIR) -lmtfa $(OTHER_LIBS) \
    -lcurl -lgmp -lgmpxx -lsqlite3 -lssl -lcrypto -levent -L/usr/lib/x86_64-linux-gnu \
    -levent_core -levent_extra -levent_pthreads -levent_openssl -lpcre2-8 \
    $(GUILE_LIBS_DIR) -l$(GUILE_LIBS) -luchardet -lmagic -ltre \
    -lrlpvalue -lunivalue -lsecp256k1 -lphtree -lX11 -lmysqlclient \
    -lz -ldl -lpthread -lreadline -lcurses -ltermcap -lrt

CPP=g++
CXX=g++
CC=gcc
LD=g++

ifdef RELEASE
	OPT= -pthread -g0 -O3 -fpermissive
	#-fno-builtin-malloc -fno-builtin-calloc -fno-builtin-realloc -fno-builtin-free 
else
	OPT= -pthread -g -O0 -fpermissive -Wunused
	#-fno-builtin-malloc -fno-builtin-calloc -fno-builtin-realloc -fno-builtin-free 
endif

CPPFLAGS= -Wmissing-declarations

CXXFLAGS=$(CPPFLAGS)  -std=c++17

LDFLAGS=-shared $(OPT)

all: mtfa_ph.so mtfa_fs3.so mtfa_fs3s.so mtfa_lib.so mtfa_db_mysql.so mtfa_su.so mtfa_cipher.so mtfa_star.so mtfa_brg.so mtfa_string_sequences.so mtfa_opencv.so mtfa_onvif.so
#mtfa_ws.so #mtfa_nary.so

#mtfa_darknet.so
#mtfa_cimg.so mtfa_gfx.so
#mtfa_va.so

#mtfa_netfilter_queue.so 
#mtfa_va.so: mtfa_va.o $(OBJS)
#	$(LD) $(LDFLAGS) $(CXXFLAGS) $(OPT) -fPIC -o mtfa_va.so mtfa_va.o $(LIBS) 

mtfa_brg.so: mtfa_brg.o $(OBJS)
	$(LD) $(LDFLAGS) $(CXXFLAGS) $(OPT) -fPIC -o mtfa_brg.so mtfa_brg.o $(LIBS) 

mtfa_db_mysql.so: mtfa_db_mysql.o $(OBJS)
	$(LD) $(LDFLAGS) $(CXXFLAGS) $(OPT) -fPIC -o mtfa_db_mysql.so mtfa_db_mysql.o $(LIBS) 

mtfa_cipher.so: mtfa_cipher.o $(OBJS)
	$(LD) $(LDFLAGS) $(CXXFLAGS) $(OPT) -fPIC -o mtfa_cipher.so mtfa_cipher.o $(LIBS) 

mtfa_ph.so: mtfa_ph.o $(OBJS)
	$(LD) $(LDFLAGS) $(CXXFLAGS) $(OPT) -fPIC -o mtfa_ph.so mtfa_ph.o $(LIBS) 

mtfa_fs3s.so: mtfa_fs3s.o $(OBJS)
	$(LD) $(LDFLAGS) $(CXXFLAGS) $(OPT) -fPIC -o mtfa_fs3s.so mtfa_fs3s.o $(LIBS) 

mtfa_fs3.so: mtfa_fs3.o $(OBJS)
	$(LD) $(LDFLAGS) $(CXXFLAGS) $(OPT) -fPIC -o mtfa_fs3.so mtfa_fs3.o $(LIBS) 

mtfa_lib.so: mtfa_lib.o $(OBJS)
	$(LD) $(LDFLAGS) $(CXXFLAGS) $(OPT) -fPIC -o mtfa_lib.so mtfa_lib.o $(LIBS) 

#mtfa_netfilter_queue.so: mtfa_netfilter_queue.o $(OBJS)
#	$(LD) $(LDFLAGS) $(CXXFLAGS) $(OPT) -fPIC -o mtfa_netfilter_queue.so mtfa_netfilter_queue.o $(LIBS) 

mtfa_su.so: mtfa_su.o $(OBJS)
	$(LD) $(LDFLAGS) $(CXXFLAGS) $(OPT) -fPIC -o mtfa_su.so mtfa_su.o $(LIBS) 

mtfa_star.so: mtfa_star.o $(OBJS)
	$(LD) $(LDFLAGS) $(CXXFLAGS) $(OPT) -fPIC -o mtfa_star.so mtfa_star.o $(LIBS) 

# mtfa_ws.so: mtfa_ws.o $(OBJS)
# 	$(LD) $(LDFLAGS) $(CXXFLAGS) $(OPT) -fPIC -o mtfa_ws.so mtfa_ws.o $(LIBS) 

#mtfa_cimg.so: mtfa_cimg.o $(OBJS)
#	$(LD) $(LDFLAGS) $(CXXFLAGS) $(OPT) -fPIC -o mtfa_cimg.so mtfa_cimg.o $(LIBS) 
#
#mtfa_gfx.so: mtfa_gfx.o $(OBJS)
#	$(LD) $(LDFLAGS) $(CXXFLAGS) $(OPT) -fPIC -o mtfa_gfx.so mtfa_gfx.o $(LIBS) 

mtfa_string_sequences.so: mtfa_string_sequences.o $(OBJS)
	$(LD) $(LDFLAGS) $(CXXFLAGS) $(OPT) -fPIC -o mtfa_string_sequences.so mtfa_string_sequences.o $(LIBS) 

mtfa_opencv.o: mtfa_opencv.cpp
	$(CXX) $(OPT) -fPIC -c $(CXXFLAGS) $(INCLUDES) -I$(OPENCV_INCLUDE_DIR) -I$(CUDA_INCLUDE_DIR) -I$(ZED_INCLUDE_DIR) mtfa_opencv.cpp -o mtfa_opencv.o
	# $(CXX) $(OPT) -fPIC -c $(CXXFLAGS) $(INCLUDES) -I$(OPENCV_INCLUDE_DIR) -I$(CUDA_INCLUDE_DIR) -I$(ZED_INCLUDE_DIR) mtfa_opencv.cpp -o mtfa_opencv.o

mtfa_opencv.so: mtfa_opencv.o
	$(LD) $(LDFLAGS) $(CXXFLAGS) $(OPT) -fPIC -o mtfa_opencv.so mtfa_opencv.o $(LIBS) \
		-L$(SHARED_LIB_DIR) -lopencv_gapi -lopencv_stitching -lopencv_alphamat -lopencv_aruco -lopencv_bgsegm -lopencv_bioinspired -lopencv_ccalib -lopencv_cudabgsegm -lopencv_cudafeatures2d -lopencv_cudaobjdetect -lopencv_cudastereo -lopencv_dnn_objdetect -lopencv_dnn_superres -lopencv_dpm -lopencv_face -lopencv_freetype -lopencv_fuzzy -lopencv_hfs -lopencv_img_hash -lopencv_intensity_transform -lopencv_line_descriptor -lopencv_mcc -lopencv_quality -lopencv_rapid -lopencv_reg -lopencv_rgbd -lopencv_saliency -lopencv_signal -lopencv_stereo -lopencv_structured_light -lopencv_phase_unwrapping -lopencv_superres -lopencv_cudacodec -lopencv_surface_matching -lopencv_tracking -lopencv_highgui -lopencv_datasets -lopencv_text -lopencv_plot -lopencv_videostab -lopencv_cudaoptflow -lopencv_optflow -lopencv_cudalegacy -lopencv_videoio -lopencv_cudawarping -lopencv_wechat_qrcode -lopencv_xfeatures2d -lopencv_shape -lopencv_ml -lopencv_ximgproc -lopencv_video -lopencv_xobjdetect -lopencv_objdetect -lopencv_calib3d -lopencv_imgcodecs -lopencv_features2d -lopencv_dnn -lopencv_flann -lopencv_xphoto -lopencv_photo -lopencv_cudaimgproc -lopencv_cudafilters -lopencv_imgproc -lopencv_cudaarithm -lopencv_core -lopencv_cudev \
 -lm -lpthread -lcudart_static -ldl -lrt -lnppc -lnppial -lnppicc -lnppidei -lnppif -lnppig -lnppim -lnppist -lnppisu -lnppitc -lnpps -lcublas -lcudnn -lcufft \
	-L$(CUDA_LIB_DIR) -lcuda \
	-L$(ZED_LIB_DIR) -lsl_zed \
	-L$(SHARED_LIB_DIR) -lfmt -lX11 -lrt -lm -lpthread
#-L$(SHARED_LIB_DIR) -lfmt -ldarknet -lX11 -lrt -lm -lpthread
# -lopencv_cvv -lopencv_hdf -lopencv_viz 

mtfa_onvif.o: mtfa_onvif.cpp
	$(CXX) $(OPT) -fPIC -c $(CXXFLAGS) $(INCLUDES) $(OPTIONAL_INCLUDE_DIRS) -I$(GSOAP_PREFIX)/include -I. -I$(GSOAP_PREFIX)/share/gsoap/plugin -I$(GSOAP_PREFIX)/share/gsoap/custom -I$(GUILE_INCLUDES) -fpermissive mtfa_onvif.cpp -o mtfa_onvif.o

mtfa_onvif.so: mtfa_onvif.o
	$(LD) $(LDFLAGS) $(CXXFLAGS) $(OPT) -fPIC -o mtfa_onvif.so mtfa_onvif.o $(LIBS) \
	$(if $(ONVIF_LIB_DIR),-L$(ONVIF_LIB_DIR)) -lonvif \
	$(GUILE_LIBS_DIR) -l$(GUILE_LIBS) \
	-L$(GSOAP_PREFIX)/lib/ -lgsoapssl++ -lgsoapck++ -lgsoap++ \
	-lfmt -lrt -lm -lpthread -lcrypto -lssl
	

#mtfa_nary.o: mtfa_nary.cpp
#	$(CXX) $(OPT) -fPIC -c $(CXXFLAGS) $(INCLUDES) -I/usr/include/glib-2.0 -I/usr/lib/x86_64-linux-gnu/glib-2.0/include mtfa_nary.cpp -o mtfa_nary.o
#
#mtfa_nary.so: mtfa_nary.o
#	$(LD) $(LDFLAGS) $(CXXFLAGS) $(OPT) -fPIC -o mtfa_nary.so mtfa_nary.o $(LIBS) -lglib-2.0
	
.cpp.o: $(INCLUDES)
	$(CXX) $(OPT) -fPIC -c $(CXXFLAGS) $(INCLUDES) $< -o $@

clean:
	rm -f *.o *.so

# Build targets stay local. Installation is explicit and requires an operator-chosen prefix.
.PHONY: install
install: all
	@test -n "$(MTFA_GUILE_ROOT)" || { echo "Set MTFA_GUILE_ROOT to the Guile extension install root" >&2; exit 2; }
	install -d "$(DESTDIR)$(MTFA_GUILE_ROOT)/mtfa"
	install -m 755 *.so "$(DESTDIR)$(MTFA_GUILE_ROOT)/mtfa/"
