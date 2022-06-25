
## == CXMPILE ===

<pre>

/* COMPILE OBJECTS                    */
/* CRTBNDCL   PGM(KOLMANN/CXMPILE) SRCFILE(KOLMANN/XDDSSRC)     */
/*            SRCMBR(CXMPILE) OUTPUT(*NONE) REPLACE(*YES)       */
/* call cxmpile ('KOLMANN' 'XDDSSRC')                           */
PGM (&LIB &SRCF)

DCL &LIB  *CHAR  10
DCL &SRCF *CHAR  10

CRTDTAARA  DTAARA(&LIB/XDDSSRC) TYPE(*CHAR) LEN(10) +
   VALUE(&SRCF) TEXT('SOURCE LIBRARY FOR  UDDS PROGRAMS')
MONMSG CPF0000

dltf qtemp/afile
monmsg cpf0000
CRTPF      FILE(QTEMP/AFILE) RCDLEN(80) OPTION(*NOLIST)

CRTDSPF    FILE(&LIB/DSPUDDS) SRCFILE(&LIB/&SRCF) +
                          SRCMBR(DSPUDDS) OPTION(*NOLIST *NOSRC) +
                          REPLACE(*YES)
CRTDSPF    FILE(&LIB/DSPFLDSF) SRCFILE(&LIB/&SRCF) +
                          SRCMBR(DSPFLDSF) OPTION(*NOLIST *NOSRC) +
                          REPLACE(*YES)


DSPFFD  FILE(QTEMP/AFILE) OUTPUT(*OUTFILE) OUTFILE(QTEMP/FFD)
DLTF   FILE(QTEMP/FFDL01)
MONMSG CPF0000
CRTLF FILE(QTEMP/FFDL01) SRCFILE(&LIB/&SRCF) SRCMBR(FFDL01) +
OPTION(*NOSRC *NOLIST)

DSPFFD  FILE(QTEMP/FFD) OUTPUT(*OUTFILE) OUTFILE(QTEMP/FFFFD)
DSPFD (QTEMP/FFD ) TYPE(*ACCPTH) OUTPUT(*OUTFILE) OUTFILE(QTEMP/KFFFD )
OVRDBF     FILE(KF) TOFILE(QTEMP/KFFFD)
OVRDBF  FFD  TOFILE(QTEMP/FFFFD)
CRTBNDCL   PGM(&LIB/DSPCHKF ) SRCFILE(&LIB/&SRCF) +
        DBGVIEW(*SOURCE)  SRCMBR(DSPCHKF ) OUTPUT(*NONE) REPLACE(*YES)
CRTBNDCL   PGM(&LIB/DSPFFCPV) SRCFILE(&LIB/&SRCF) +
        DBGVIEW(*SOURCE)  SRCMBR(DSPFFCPV) OUTPUT(*NONE) REPLACE(*YES)

 CRTBNDRPG  PGM(&LIB/DSPFLDS) SRCFILE(&LIB/&SRCF) +
    SRCMBR(DSPFLDS) DBGVIEW(*SOURCE) OUTPUT(*NONE) REPLACE(*YES)


DLTF   FILE(QTEMP/REL)
MONMSG CPF0000
DLTF   FILE(QTEMP/SEL)
MONMSG CPF0000
DLTF   FILE(QTEMP/DBR)
MONMSG CPF0000

DSPFD      FILE(QTEMP/FFD) TYPE(*ACCPTH) +
  OUTPUT(*OUTFILE) OUTFILE(QTEMP/REL) OUTMBR(*FIRST *ADD)
DSPFD FILE(QTEMP/FFDL01) TYPE(*SELECT) OUTPUT(*OUTFILE) OUTFILE(QTEMP/SEL)
CRTDSPF    FILE(&LIB/DSPFFRRF) SRCFILE(&LIB/&SRCF) +
                          SRCMBR(DSPFFRRF) OPTION(*NOLIST *NOSRC) +
                          REPLACE(*YES)

DSPDBR     FILE(QTEMP/FFD) OUTPUT(*OUTFILE) +
   OUTFILE(QTEMP/DBR) OUTMBR(*FIRST *REPLACE)

DLTF   FILE(QTEMP/ACC)
MONMSG CPF0000
DSPFD FILE(QTEMP/FFDL01) TYPE(*ACCPTH) OUTPUT(*OUTFILE) OUTFILE(QTEMP/ACC)

 CRTBNDRPG  PGM(&LIB/DISP_UPD) SRCFILE(&LIB/&SRCF) +
                          SRCMBR(DISP_UPD) DBGVIEW(*ALL) +
                          OUTPUT(*PRINT) REPLACE(*YES)

CRTBNDCL   PGM(&LIB/DSPFFCPP) SRCFILE(&LIB/&SRCF) +
                          SRCMBR(DSPFFCPP) OUTPUT(*NONE) +
                          REPLACE(*YES) DBGVIEW(*SOURCE)
CRTBNDCL   PGM(&LIB/DSPFFR) SRCFILE(&LIB/&SRCF) +
      DBGVIEW(*SOURCE)    SRCMBR(DSPFFR) OUTPUT(*NONE) REPLACE(*YES)
CRTBNDCL   PGM(&LIB/DSPCRTWRK) SRCFILE(&LIB/&SRCF) +
      DBGVIEW(*SOURCE)    SRCMBR(DSPCRTWRK) OUTPUT(*NONE) REPLACE(*YES)
CRTBNDCL   PGM(&LIB/NUMTOBIN) SRCFILE(&LIB/&SRCF) +
      DBGVIEW(*SOURCE)    SRCMBR(NUMTOBIN) OUTPUT(*NONE) REPLACE(*YES)

CRTBNDRPG  PGM(&LIB/DSPFFRR) SRCFILE(&LIB/&SRCF) +
    SRCMBR(DSPFFRR) DBGVIEW(*SOURCE) OUTPUT(*NONE) REPLACE(*YES)

CRTCMD     CMD(&LIB/DSPFF) PGM(*LIBL/DSPFFCPP) +
                          SRCFILE(&LIB/&SRCF) SRCMBR(DSPFF) +
                          VLDCKR(DSPFFCPV)

CRTDSPF    FILE(&LIB/DSPQRYF) SRCFILE(&LIB/&SRCF) +
                          SRCMBR(DSPQRYF) OPTION(*NOLIST *NOSRC) +
                          REPLACE(*YES)
CRTBNDCL   PGM(&LIB/DSPDVR) SRCFILE(&LIB/&SRCF) +
       DBGVIEW(*SOURCE)   SRCMBR(DSPDVR) OUTPUT(*NONE) REPLACE(*YES)



ENDPGM
</pre>

## == DISP_UPD.RPGLE ===
<pre>
     H*eywords++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
     H OPTION(*NODEBUGIO)  ALWNULL(*USRCTL)
     H DFTACTGRP(*NO) ACTGRP(*CALLER) DFTNAME(DISP_UPD)
     F*
     F*  REQUIRES FILE  QTEMP/FFD  TO COMPILE
     F*  use cmd DSPFFD  FILE(&LIB/&FILE) OUTPUT(*OUTFILE) OUTFILE(QTEMP/FFD)

     FFFD       IF   E             DISK
     FDSPUDDS   CF   F  803        WORKSTN
     F                                     INFDS(INFDS)


     D/COPY XDDSSRC,ERRNO_H

      //  to convert numeric to binary
     D NUMTOBIN        PR                  extpgm('NUMTOBIN')
     D  NUM                          15P 0
     D  BAN2                          2
     D  BAN4                          4
     D  BINTYP                        1    CONST

      *
     D A               S            255
     D RU              S            255    varying
     D RW              S              1
     D CL              S              1
     D FNC             S              1
     D OUTLEN          S              2
     D INLEN           S              2
     D IPL             S              5  0
     D ROW             S              3  0
     D XROW            S              3  0
     D COL             S              3  0
     D KEYSOK          S              1
     D LENDSC          S              3  0
     D LENWRK          S              5  0
     D STRX            S              5  0
     D ENDX            S              5  0
     D VX              S              5  0
     D X               S              5  0
     D X1              S              5  0
     D X2              S              5  0
     D XX              S              5  0
     D XP              S              5  0
     D MX              S              5  0
     D ONCE            S              1
     D RBA             S              2
     D LF              S              5  0
     D ST              S              5  0
     D Y               S              5  0
     D Z               S              5  0
     D OFF             S              5  0
     D CGKY            S              1
     D UPDDONE         S              1
     D SUPZ            S              1
     D NUMFLD          S              5  0
     D WX              S              5  0
     D NUMKEY          S              5  0
     D NUMFKY          S              5  0
     D SCRST           S             10
     D SCRSTN          S              1
     D KEYA            S            800
     D RRNA            S             11  0
     D RRNI            S             10I 0
     D RRN             S             11  0
     D REHEAD          S              1
     D NEWRU           S              1
     D WRTRRN          S              1
     D LVX             S              5  0
     D LVL             S              5  0
     D K1              S              5  0
     D K2              S              5  0
     D Z1              S              5  0
     D W               S              5  0
     D WK2             S              2
     D MSSG            S             32
      *
     D BASE            S              5  0
     D INZ             S              1

     D                 DS
     D TEXT500                      500
     D LVW                           10    DIM(50) overlay(TEXT500:1)

     D TEXT800         S            800
     D KW              S            800

     D                 DS
     D WRK11                   1     11
     D NUM11                   1     11S 0

     D                 DS
     D NUSA                    1     60
     D NUS                     1     60S 0
     D                 DS
     D NUPA                    1     60
     D NUP                    29     60P 0

     D NUC             S             15P 0
     D BAN2            S              2
     D BAN4            S              4

     D                 DS
     D NUFA                    1     60A
     D NUF                     1     23A
     D NUF1                    1     14A

     D                 DS
     D result8                        8F
     D NUFW8                   1      8A

     D                 DS
     D result4                        4F
     D NUFW4                   1      4A

     D WRU             S             61
     D WRX             S             64
     D WRXWRD          C                   '0                              -
     D                                                                     -'
     D WRSWRD          C                   '0                              -
     D                                                                  -'
     D WRV             S             60    varying

     D FLT14           S             14
     D FLT23           S             23

      *  Field attributes
     D S               S              5  0 DIM(9000)
     D E               S              5  0 DIM(9000)
     D Q               S              5  0 DIM(9000)
     D L               S              5  0 DIM(9000)
     D C               S              3  0 DIM(9000)
     D P               S              3  0 DIM(9000)
     D B               S              2    DIM(9000) ASCEND
     D I               S              2    DIM(9000)
     D N               S             10    DIM(9000)
     D T               S              1    DIM(9000)
     D V               S              1    DIM(9000)
     D KY              S              1    DIM(9000)
     D KE              S             10    DIM(128)
     D R               S              3  0 DIM(9000)
     D K               S              1    DIM(800)
     D NA              S              1    DIM(10)
     D NU              S              1    DIM(60)
     D LV              S             10    DIM(50)
     D MSG             S             32    DIM(8) CTDATA PERRCD(1)
     D CNS             S             79    DIM(2) CTDATA PERRCD(1)
     D CRS             S              1    DIM(16) CTDATA PERRCD(16)

      * populated by Rrecode functions
     D                 DS
     D  DATA                   1  32048
     D  D                      1  32048    DIM(32048)


     D                 DS
     D  ID                     1    800
     D                                     DIM(800)
     D  IDA                    1    800
     D  ID0                    1     80
     D  ID1                   81    160
     D  ID2                  161    240
     D  ID3                  241    320
     D  ID4                  321    400
     D  ID5                  401    480
     D  ID6                  481    560
     D  ID7                  561    640
     D  ID8                  641    720
     D  ID9                  721    800
     D                 DS
     D  BIN                    1      2B 0
     D  HX1                    2      2
     D  HX2                    1      2
     D                 DS
     D  PCK                    1      1P 0
     D  PCK1                   1      1
     D                 DS
     D  SGN                    1      1S 0
     D  SGN1                   1      1

     D                 DS
     D  BIN4                   1      4B 0
     D  BY4                    1      4

     D                 DS
     D  BIN2                   1      2B 0
     D  BY2                    1      2

     D                 DS
     D  FLT4                   1      4F
     D  FL4                    1      4

     D                 DS
     D  FLT8                   1      8F
     D  FL8                    1      8

     D*

     D RLEN            S              5  0
     D RLENTH          S              5
     D LENF            S              5  0


     D*
     D INFDS           DS
     D  CURLOC               370    371
     D                 DS
     D KEYLN                   1      4S 0
     D KEYLNA                  1      4

     DDISP_UPD         PR
     D                                1
     D                                1
     D                                4
     D                                1
     D                              500
     D                                5
     D                              800
     D                               10
     D                               10
     D                               10
     D                               10I 0
     D                                1

     DDISP_UPD         PI
     D   ALL                          1
     D   RTN                          1
     D   KEYLNG                       4
     D   UPDF                         1
     D   SCNLV                      500
     D   SCNLVL                       5
     D   SCNKEY                     800
     D   FILE                        10
     D   LIB                         10
     D   MBR                         10
     D   RCDL                        10I 0
     D   ACCTP                        1


     D libfile         S             25A

     D @LOOP           C                   '1'
     D @FALSE          C                   '0'
     D @TRUE           C                   '1'

     D SND             C                   X'71'
     D SNR             C                   X'73'
     D RED             C                   X'42'
     D RDM             C                   X'52'
     D ESC             C                   X'04'
     D CLR             C                   X'40'
     D CC1             C                   X'00'
     D CC2             C                   X'08'
     D SBA             C                   X'11'
     D IC              C                   X'13'
     D WTD             C                   X'11'
     D WER             C                   X'21'
     D SF              C                   X'1D'
     D ATC             C                   X'20'
     D ATN             C                   X'24'
     D X00             C                   X'00'
     D X01             C                   X'01'
     D X02             C                   X'02'
     D X03             C                   X'03'
     D X0D             C                   X'0D'
     D X0F             C                   X'0F'
     D X000            C                   X'0000'
     D X1F             C                   X'1F'
     D X20             C                   X'20'
     D X22             C                   X'22'
     D X25             C                   X'25'
     D X26             C                   X'26'
     D X31             C                   X'31'
     D X32             C                   X'32'
     D X33             C                   X'33'
     D X36             C                   X'36'
     D X37             C                   X'37'
     D X38             C                   X'38'
     D X39             C                   X'39'
     D X3B             C                   X'3B'
     D XB7             C                   X'B7'
     D XB8             C                   X'B8'
     D X40             C                   X'40'
     D X43             C                   X'43'
     D X47             C                   X'47'
     D X60             C                   X'60'
     D X67             C                   X'67'
     D X9F             C                   X'9F'
     D XF0             C                   X'F0'
     D XD0             C                   X'D0'
     D X4000           C                   X'4000'
     D X4800           C                   X'4800'
     D X4F06           C                   X'4F06'
     D X6000           C                   X'6000'
     D X6706           C                   X'6706'
     D CLRWTD          C                   X'044004112000'
     D RDDSP           C                   X'0411200804524000'
     D FFA1            S              1    INZ(X'40')
     D FFA2            S              1    INZ(X'00')
     D FFN1            S              1    INZ(X'47')
     D FFN2            S              1    INZ(X'06')

     D  F1             C                   CONST(X'31')
     D  F2             C                   CONST(X'32')
     D  F3             C                   CONST(X'33')
     D  F4             C                   CONST(X'34')
     D  F5             C                   CONST(X'35')
     D  F6             C                   CONST(X'36')
     D  F7             C                   CONST(X'37')
     D  F8             C                   CONST(X'38')
     D  F9             C                   CONST(X'39')
     D  F10            C                   CONST(X'3A')
     D  F11            C                   CONST(X'3B')
     D  F12            C                   CONST(X'3C')
     D  F13            C                   CONST(X'B1')
     D  F14            C                   CONST(X'B2')
     D  F15            C                   CONST(X'B3')
     D  F16            C                   CONST(X'B4')
     D  F17            C                   CONST(X'B5')
     D  F18            C                   CONST(X'B6')
     D  F19            C                   CONST(X'B7')
     D  F20            C                   CONST(X'B8')
     D  F21            C                   CONST(X'B9')
     D  F22            C                   CONST(X'BA')
     D  F23            C                   CONST(X'BB')
     D  F24            C                   CONST(X'BC')
     D  Clear          C                   CONST(X'BD')
     D  Enter          C                   CONST(X'F1')
     D  Help           C                   CONST(X'F3')
     D  Rolldown       C                   CONST(X'F4')
     D  Rollup         C                   CONST(X'F5')
     D  Print          C                   CONST(X'F6')
     D  Recd_Bksp      C                   CONST(X'F8')
     D  Auto_Enter     C                   CONST(X'3F')
      * /free
      *    dcl-ds BeforeNulls qualified ;
      *      F001 ind ;
      *      F002 ind ;
      *      F003 ind ;
      *      F004 ind ;
      *      F005 ind ;
      *    end-ds ;
      * /end-free
      *
     D KOLMANN_TESTPFN_TESTR_nmap_t...
     D                 DS                  qualified align
     D   ACTIV                         N
     D   NULL1                         N
     D   CMPNO                         N
     D   NULL2                         N
     D   PLTNO                         N
     D   PRDNO                         N
     D   OPBAL                         N
     D   SERVU                         N
     D   QTY                           N
     D   QTYF                          N
     D   CCYYMMDD                      N
     D   HHMMSS                        N
     D   DATTIM                        N
     D   VTEXT                         N
     D   DESCP                         N
     D   DESCP2                        N

     D KOLMANN_TESTPFN_TESTR_nkmap_t...
     D                 DS                  qualified align
     D   ACTIV                         N
     D   CMPNO                         N
     D   PRDNO                         N
     D   OPBAL                         N
     D   SERVU                         N



      *   RPG FILE I/O is replaced by C Rrecord function calls
      *  RECORD FUNCTION DATA STRUCTURES


     Dp_RFILE          S               *
     DRFILE            DS                  qualified based(p_RFILE) align
     D   res1                        16A
     D   in_buf                        *
     D   out_buf                       *
     D   res2                        48A
     D   RIOFB                             LIKEDS(RIOFB_T)
     D   res3                        32A
     D   buf_length                  10U 0
     D   res4                        28A
     D   in_null_map                   *
     D   out_null_map                  *
     D   null_key_map                  *
     D   res5                        48A
     D   min_length                  10I 0
     D   null_map_len                 5I 0
     D   nullkymaplen                 5I 0
     D   res6                         8A

     D MAJMINRC        DS                  QUALIFIED  align
     D   major_rc                     2A
     D   minor_rc                     2A


     D SYSSTRUCT       DS                  QUALIFIED  align
     D                                      based(RIOFB_T.R_sysparm)
     D   sysparm_ext                   *
     D   Maj_Min                           LIKEDS(MAJMINRC)
     D   res1                        12A

     D p_RIOFB         S               *
     D  RIOFB_T        DS                  qualified based(p_RIOFB) ALIGN
     D   R_key                         *
     D   R_sysparm                     *
     D   R_rrn                       10U 0
     D   R_num_bytes                 10I 0
     D   R_blk_count                  5I 0
     D   R_blk_fillby                 1A
     D   R_dup_key                   10I 0
     D   R_icf_locate                10I 0
     D   R_res1                      10I 0
     D   R_res2                      20A

     D in_p            S               *
     D  XN             DS                   Based(in_p) likeds(RFILE)
     D out_p           S               *
     D  XUT            DS                   Based(out_p) likeds(RFILE)
     D fb_p            S               *
     D  fb             DS                   Based(fb_p) likeds(RIOFB_T)



     D null_wrk_p      S               *
     D null_wrk        S              1A   Based(null_wrk_p)

     D                 DS
     D Wnull                   1   9000A
     D H                       1   9000A   DIM(9000)


     D key             S            800A   based(key_p)
     D keysv_p         S               *
     D keysv           S            800A   based(keysv_p)
     D msgERR          S             52A

     D RCDLEN          S            300A

     D buf_p           S               *
     D record          S          32048A   based(buf_p)

     D j               S             10U 0
     D len             S             10U 0
     D lenb            S             10U 0
     D opts            S             10I 0
     D i_ret           S             10I 0
     D ErrMsg          S            256A

      *  RECORD FUNCTION CONSTANTS used in fuction parameters
    #D #RRN_EQ         S             10I 0 inz(x'08000300')
     D #KEY_EQ         S             10I 0 inz(x'0B000100')
     D #KEY_GT         S             10I 0 inz(x'0D000100')
     D #KEY_LT         S             10I 0 inz(x'09000100')
     D #KEY_LE         S             10I 0 inz(x'0A000100')
     D #KEY_GE         S             10I 0 inz(x'0C000100')
     D #KEY_NEXTUNQ    S             10I 0 inz(x'05000100')
     D #KEY_PREVUNQ    S             10I 0 inz(x'06000100')
     D #KEY_NEXTEQ     S             10I 0 inz(x'0E000100')
     D #KEY_PREVEQ     S             10I 0 inz(x'0F000100')

     D #FIRST          S             10I 0 inz(x'01000300')
     D #LAST           S             10I 0 inz(x'02000300')
     D #NEXT           S             10I 0 inz(x'03000300')
     D #PREVIOUS       S             10I 0 inz(x'04000300')

     D #START_FRC      S             10I 0 inz(x'03000004')
     D #START          S             10I 0 inz(x'01000004')
     D #END_FRC        S             10I 0 inz(x'04000004')
     D #END            S             10I 0 inz(x'02000004')

     D #NO_LOCK        S             10I 0 inz(x'00000001')
     D #DFT            S             10I 0 inz(x'0B000100')
     D #NO_POSITION    S             10I 0 inz(x'00100000')
     D #PRIOR          S             10I 0 inz(x'00001000')
     D #DATA_ONLY      S             10I 0 inz(x'00000002')
     D #NULL_KEY_MAP   S             10I 0 inz(x'00000008')

     D #READ_NEXT      S             10I 0 inz(3)
     D #READ_PREV      S             10I 0 inz(4)

     D #NOTNULLVALUE   S              1A   inz('0')
     D #NULL_VALUE     S              1A   inz('1')
     D #MAPPING_ERROR  S              1A   inz('2')
     D #NULL           S              1A   inz(x'00')


      *  RECORD FUNCTION PROTOTYPES
      // Open a Record File for I/O Operations
      //_RFILE *_Ropen(const char * filename, const char * mode, ...);
     D open            PR              *   EXTPROC(*CWIDEN:'_Ropen')
     D   filename                      *   value options(*string)
     D   mode                          *   value options(*string)
      //Read the First Record
      */_RIOFB_T *_Rreadf (_RFILE *fp, void *buf, size_t size, int opts);
     D Rreadf          PR              *   extproc('_Rreadf')
     D   fp                                like(p_RFILE) value
     D   buf                           *   value
     D   size                        10U 0 value
     D   opts                        10I 0 value
      */_RIOFB_T     *_Rreadn (_RFILE *fp, void *buf, size_t size, int opts);
      */ Read the Next Record?
     D Rreadn          PR              *   extproc('_Rreadn')
     D   fp                                like(p_RFILE) value
     D   buf                           *   value
     D   size                        10U 0 value
     D   opts                        10I 0 value
      */ Close the file
      */ int          _Rclose    (_RFILE *);
     D close           PR            10I 0 extproc('_Rclose')
     D   fp                                like(p_RFILE) value
      */ Write the Next Record
      //_RIOFB_T * _Rwrite(_RFILE *fp, void *buf, size_t size);
     D Rwrite          PR              *   extproc('_Rwrite')
     D   fp                                like(p_RFILE) value
     D   buf                           *   value
     D   size                        10U 0 value
      */Read a Record by Key?
      //_RIOFB_T *_Rreadk(_RFILE *fp, void *buf, size_t size,
      // int opts, void *key, unsigned int keylen);
     D Rreadk          PR              *   extproc('_Rreadk')
     D   fp                                like(p_RFILE) value
     D   buf                           *   value
     D   size                        10U 0 value
     D   opts                        10I 0 value
     D   key                           *   value
     D   keylen                      10U 0 value
      */Read a Record by Relative Record Number
      //_RIOFB_T *_Rreadd (_RFILE *fp, void *buf, size_t size,
      // int opts, long rrn);
     D Rreadd          PR              *   extproc('_Rreadd')
     D   fp                                like(p_RFILE) value
     D   buf                           *   value
     D   size                        10U 0 value
     D   opts                        10I 0 value
     D   rrn                         10I 0 value
      */ Write a Record Directly?
      //_RIOFB_T *_Rwrited(_RFILE *fp, void *buf, size_t size,
      //  unsigned long rrn};
     D Rwrited         PR              *   extproc('_Rwrited')
     D   fp                                like(p_RFILE) value
     D   buf                           *   value
     D   size                        10U 0 value
     D   rrn                         10I 0 value
      */ Update a Record
      // _RIOFB_T *_Rupdate(_RFILE *fp, void *buf, size_t size);
     D Rupdate         PR              *   extproc('_Rupdate')
     D   fp                                like(p_RFILE) value
     D   buf                           *   value
     D   size                        10U 0 value
      */ Delete a Record
      //_RIOFB_T     *_Rdelete   (_RFILE *);
     D Rdelete         PR              *   extproc('_Rdelete')
     D   fp                                like(p_RFILE) value
      */ Release record lock
      //int _Rrlslck(_RFILE *fp);
     D Rrlslck         PR            10I 0 extproc('_Rrlslck')
     D   fp                                like(p_RFILE) value
      */ Position to a Record , with lock
      //_RIOFB_T *_Rlocate(_RFILE *fp, void *key, int klen_rrn, int opts);
     D Rlocate         PR              *   extproc('_Rlocate')
     D   fp                                like(p_RFILE) value
     D   key                           *   value
     D   klenrrn                     10U 0 value
     D   opts                        10I 0 value
      //_RIOFB_T *_Rwrread(_RFILE *fp, void *in_buf, size_t in_buf_size,
      //void *out_buf, size_t out_buf_size);
      */Write and Read a Record (separate buffers)?
     D Rwrread         PR              *   extproc('_Rwrread')
     D   fp                                like(p_RFILE) value
     D   inbuf                         *   value
     D   inbufsz                     10U 0 value
     D   outbuf                        *   value
     D   outbufsz                    10U 0 value
      */Read the Previous Record
      //_RIOFB_T *_Rreadp(_RFILE *fp, void *buf, size_t size, int opts);
     D Rreadp          PR              *   extproc('_Rreadp')
     D   fp                                like(p_RFILE) value
     D   buf                           *   value
     D   size                        10U 0 value
     D   opts                        10I 0 value
      */Read the Last Record
      //_RIOFB_T *_Rreadl(_RFILE *fp, void *buf, size_t size, int opts);
     D Rreadl          PR              *   extproc('_Rreadl')
     D   fp                                like(p_RFILE) value
     D   buf                           *   value
     D   size                        10U 0 value
     D   opts                        10I 0 value
      */Read the Same Record?
      //_RIOFB_T *_Rreads(_RFILE *fp, void *buf, size_t size, int opts);
     D Rreads          PR              *   extproc('_Rreads')
     D   fp                                like(p_RFILE) value
     D   buf                           *   value
     D   size                        10U 0 value
     D   opts                        10I 0 value

      //int           _Rfeod     (_RFILE *);
      //int           _Rfeov     (_RFILE *);
      //_RIOFB_T *_Rupfb(_RFILE *fp);
      //void          _Rformat   (_RFILE *, char *);
      //void          _Rindara   (_RFILE *, char *);
      //_RIOFB_T     *_Rreadindv (_RFILE *, void *, size_t, int);
      //_XXIOFB_T *_Riofbk(_RFILE *fp);
      //_XXOPFB_T *_Ropnfbk(_RFILE *fp);
      //int           _C_Qry_Null_Map(_RFILE *, int);
      //int           _C_Qry_Null_Key_Map(_RFILE *, int, int);
      //_RIOFB_T     *_Rwriterd  (_RFILE *, void *, size_t);

      //
      //The following null field macros are defined in recio.h:
      //Element Description
      //_CLEAR_NULL_MAP(file, type)
      //Clears the null output field map that indicates that there are
      //no null fields in the record to be written to file. type is a
      //typedef that corresponds to the null field map for the current
      //record format.
      //_CLEAR_UPDATE_NULL_MAP(file, type)
      //Clears the null input field map that indicates that no null
      //fields are in the record to be written to file. type is a typedef
      //that corresponds to the null field map for the current record
      //format.
      //_QRY_NULL_MAP(file, type)
      //Returns the number of fields that are null in the previously
      //read record. type is a typedef that corresponds to the null
      //field map for the current record format.
      //_CLEAR_NULL_KEY_MAP(file, type)
      //Clears the null key field map so that it indicates no null key
      //fields in the record to be written to file. type is a typedef that
      //corresponds to the null key field map for the current record
      //format.
      //_SET_NULL_MAP_FIELD(file, type, field)
      //Sets the specified field in the output null field map so that
      //field is considered NULL when the record is written to file.
      //_SET_UPDATE_NULL_MAP_FIELD(file, type, field)
      //Sets the specified field in the input null field map so that field
      //is considered null when the record is written to file. type is a
      //typedef that corresponds to the null key field map for the
      //record format.
      //_QRY_NULL_MAP_FIELD(file, type, field)
      //Returns 1 if the specified field in the null input field map indicates
      //that the field is to be considered null in the previously
      //read record. If field is not null, it returns zero. type is a
      //typedef that corresponds to the NULL key field map for the
      //current record format.
      //_SET_NULL_KEY_MAP_FIELD(file, type, field)
      //Sets the specified field map that indicates that the field will
      //be considered null when the record is read from file. type is a
      //typedef that corresponds to the null key field map for the
      //current record format.
      //_QRY_NULL_KEY_MAP(file, type)
      //Returns the number of fields that are null in the key of the
      //previously read record. type is a typedef that corresponds to
      //the null field map for the current record format.
      //_QRY_NULL_KEY_MAP_FIELD(file, type, field)
      //Returns 1 if the specified field in the null key field map indicates
      //that field is to be considered null in the previously read
      //record. If field is not null, it returns zero. type is a typedef
      //that corresponds to the null key field map for the current
      //record format.
      //

     IDSPUDDS   NS  02
     I                                  3    3  AID
     I                                  4   83  ID0
     I                                 84  163  ID1               20
     I                                164  243  ID2               21
     I                                244  323  ID3               22
     I                                324  403  ID4               23
     I                                404  483  ID5               24
     I                                484  563  ID6               25
     I                                564  643  ID7               26
     I                                644  723  ID8               27
     I                                724  803  ID9               28


      /FREE
             BASE = 0;

             IF  ONCE  =  ' ';
                EXSR      @INITZ  ;
             ENDIF;

         //   START        TAG
           DOW       @LOOP = @LOOP;

           IF  RTN  = '3';

              IF *INU1;
                KEYA =  SCNKEY;
              ENDIF;
              IF *INU2;
                RRNA =  %DEC(%SUBST(SCNKEY:1:11):11:0);
              ENDIF;
                RTN = '0';
                AID = '1';
            ELSE;
              RTN  = '0';
              READ(E)   DSPUDDS;
           ENDIF;

        //  CF3 EXIT
           IF  AID  = X33;
            LEAVE;
           ENDIF;

        //  CF2 RETURN
           IF  AID  = X32;
            RTN = '1';
            LEAVE;
           ENDIF;

        // CF1 HEX A FIELD
           IF  AID  = X31;
           Y = %LOOKUPLE( CURLOC : B );
           IF Y > 0;
            IF KY(Y) <= '1';
              EXSR      @HXDSP;
              REHEAD  = '1';
              EXSR      @PUTHED;
              REHEAD  = ' ';
             ENDIF;
            ENDIF;
           ENDIF;

        //  CF20 MORE FIELDS
           IF  AID  = XB8;

            LVX   = LVL + 1;
            IF   LV(LVX)  <> *BLANK;
              LVL = LVL +1 ;

              LVW  = LV;
              SCNLV = TEXT500;
              SCNLVL = %EDITC(LVL :'X');

            SCNKEY = *BLANKS;
           IF  *INU1;
                SCNKEY = KEYA;
           ENDIF;
           IF  *INU2;
                SCNKEY = %EDITC(RRNA:'X');
           ENDIF;

               RTN = '3';
               LEAVE;
             ENDIF;
           ENDIF;

       //  CF19 PREVIOUS FIELDS
           IF  AID  = XB7;

            LVX   = LVL - 1;
            IF   LVX     >= 0 ;
              LVL = LVL - 1 ;

              LVW  = LV;
              SCNLV = TEXT500;
              SCNLVL = %EDITC(LVL :'X');

                SCNKEY = *BLANKS;
           IF  *INU1;
                SCNKEY = KEYA;
           ENDIF;
           IF  *INU2;
                SCNKEY = %EDITC(RRNA:'X');
           ENDIF;

               RTN = '3';
               LEAVE;
             ENDIF;
           ENDIF;

          // 1 ENTER  4 ROLL DN  5 ROLL UP
          // F6 = X36  F9 = X39  F11 = X3B
           IF  AID  = '1'or AID = '4' or AID = '5' or
               AID  = X36 or AID = X39 or AID = X3B;
           ELSE;
            MX = 1;         // INVALID KEY
            EXSR  @ERROR;
           ENDIF;

          //       UPDATE MODE
           IF  UPDF    = 'Y';
     C*
     C*The _RFILE structure defined in the <recio.h> file contains pointers
     C*to the input, output and key null field maps,
     C*and the lengths of these maps (null_map_len and null_key_map_len).
     C*When you write to a database file, you specify which fields are null
     C*with a character '1'.
     C*If a field is not null you specify the character '0'.
     C*This is specified in the null field map pointed to
     C*by the out_null_map pointer.
     C*If the file does not contain any null capable fields,
     C*but has been opened with nullcap=Y, your program must set each
     C*field in the null field map to the character '0'.
     C*This must be done prior to writing any data to the file.
     C*
     C*When you read from a database file, the corresponding byte
     C*in the null field map is indicated with a character '1'
     C*if the field is considered null.
     C*This is specified in the  null field map pointed to by
     C*ithe in_null_map pointer.
     C*The null key field map consists of one byte for each field in the key
     C*for the current record format.
     C*If you are reading a database file by key which has null fields, you
     C*must first indicate in the null key map pointed to
     C*by null_key_map which fields contain null.
     C*Specify character '1' for any field to be considered null,
     C*and character '0' for the other fields.
     C*When the _Rupdate() function is called to update a file
     C*which has been opened to allow null field processing,
     C*the system input buffer is used.
     C*As a result, the database requires that an input null field map
     C*be provided through the in_null_map pointer.
     C*Prior to calling _Rupdate(), the user must clear and then set the
     C*input null field map (using the in_null_map pointer)
     C*according to the data which will be used to update
     C*the record.
     C*
     C*You can use the #pragma mapinc directive to generate typedefs
     C*that correspond to the null field maps.
     C*You can cast the null field map pointers in the _RFILE
     C*structures to these types to manipulate these maps.
     C*The ILE C for AS/400 Language Reference contains the syntax and
     C*description of the #pragma mapinc directive.
     C*Null field macros have also been provided in the <recio.h> file to assist
     C*users in clearing and setting the null field maps in their programs.

             UPDDONE = @FALSE;
        // F6  LOP IS LAST OPERATION,  CHK INSTEAD THAT RECORD IS LOCKED FOR
             IF *INU1 AND AID = X36 ;
        // and LOP1 = X01 OR LOP1 = X03);
               EXSR @UPD;
       //        EXCEPT UPDATREC;

            fb_p = Rreads(in_p  : buf_p : lenb : #DFT   );
            record = data;
            fb_p = Rupdate(in_p  : buf_p : RCDL  );
            UPDDONE = @TRUE;
             ENDIF;

             IF *INU2 AND AID = X36  ;
       // and (LOP2 = X01 OR LOP2 = X02);
               EXSR @UPD;
       //        EXCEPT UPDATREC;
            fb_p = Rreads(in_p  : buf_p : lenb : #DFT   );
            record = data;
            fb_p = Rupdate(in_p  : buf_p : RCDL  );
            UPDDONE = @TRUE;
             ENDIF;

           // F9
             IF AID = X39;
               EXSR   @UPD;
        //       EXCEPT ADDREC;

           // Set NULL byte MAP
       KOLMANN_TESTPFN_TESTR_nmap_t  = *all'0';
       KOLMANN_TESTPFN_TESTR_nkmap_t = *all'0';

            xn.in_null_map = %addr(KOLMANN_TESTPFN_TESTR_nmap_t);
            xn.null_key_map = %addr(KOLMANN_TESTPFN_TESTR_nkmap_t);
            xn.out_null_map = %addr(KOLMANN_TESTPFN_TESTR_nmap_t);
            XN.NULL_MAP_LEN = numfld;
            XN.nullkymaplen = numkey;
            record = data;
            fb_p = Rwrite(in_p  : buf_p : RCDL  );
             ErrMsg = %str(strerror(errno));
             UPDDONE = @TRUE;
            ENDIF;

        // F11
             IF *INU1 AND AID = X3B ;
        // and LOP1 = X01 OR LOP1 = X03);
        //       EXCEPT DELREC;
            fb_p = Rreads(in_p  : buf_p : lenb : #DFT   );
            fb_p = Rdelete(in_p  );
             ErrMsg = %str(strerror(errno));
               UPDDONE = @TRUE;
              ENDIF;

             IF *INU2 AND AID = X3B ;
       // and (LOP2 = X01 OR LOP2 = X02);
         //      EXCEPT DELREC;
            fb_p = Rreads(in_p  : buf_p : lenb : #DFT   );
            fb_p = Rdelete(in_p  );
               UPDDONE = @TRUE;
              ENDIF;

             ENDIF;


          IF  RTN = '3' OR UPDDONE = @TRUE;
          ELSE;
            EXSR      @PCKD;
          ENDIF;


        // CONT1  GET A RECORD, KEY FROM DATA

            EXSR      @GETF ;
            EXSR      @PUTF ;
            EXSR      @KEYIN;

          ENDDO ;

           *INLR = *ON;
           i_ret = close(in_p);


       //   @@@@@@@  @INITZ @@@@@@@@@@@@@@@@@@@@@@@@@@
         BEGSR  @INITZ;
                ONCE   =  '1';


            in_p = %ALLOC(500);
            fb_p = %ALLOC(500);
            buf_p = %ALLOC(32048);
            keysv_p = %ALLOC(800);

            libfile = %trim(lib) + '/' + %trim(file)  + x'00';


         SELECT;
            WHEN ACCTP = 'A' ;
            exsr      OPENARR;
            WHEN ACCTP = 'K' ;
            exsr      OPENKEY;
            OTHER;
         ENDSL;

            KEYLNA = KEYLNG  ;
            EXSR      @INIT   ;
            EXSR      @GETFLD ;
            EXSR      @GETADD ;
            EXSR      @PUTHED ;
            EXSR      @KEYIN  ;
            INZ   = '1';
            EXSR      @PCKD   ;
            INZ   = ' ';


         ENDSR;

        Begsr OPENARR;
          // Open arrival seq
            in_p = *NULL;
            in_p = open(libfile :  'rr+,nullcap=Y,arrseq=Y');
             if        in_p = *NULL;
                  MsgERR = 'open failed!';
                 dsply  msgERR;
                 *inlr = *on;
                 return;
             endif;
         ENDSR;

         Begsr OPENKEY  ;
          // Open KEY seq
                 in_p = *NULL;
                 in_p = open(libfile  : 'rr+,nullcap=Y ');
              if        in_p = *NULL;
                  MsgERR = 'open failed!';
                 dsply  msgERR;
                 *inlr = *on;
                 return;
             endif;
         ENDSR;




       //   @@@@@@@  @PCKD  @@@@@@@@@@@@@@@@@@@@@@@@@@

          BEGSR   @PCKD ;

            //  CONVERT  KEY DATA
            IF  *INU1 ;
               EXSR  @CVTKEY;
            ENDIF;
            IF  *INU2 ;
               EXSR  @CVTRRN;
            ENDIF;

          ENDSR;

       //   @@@@@@@  @CVTKEY  @@@@@@@@@@@@@@@@@@@@@@@@

          BEGSR   @CVTKEY;

       // EXTRACT THE KEY FIELD DATA FROM THE INCOMING STRING

         // FOR EACH KEY FIELD, CHECK IF FIELD WAS MODIFIED, AND IF SO MOVE
         // THE MODIFIED DATA INTO THE COMPOSITE KEY

         K1 = 0;
         K2 = 0;
         W  = 1;

           FOR  Y  = 1  TO NUMKEY ;

       //  MOVE A KEY FIELDS DATA FROM ID ARRAY (SCREEN) TO K ARRAY (KEY FIELDS)

            //  GET SIZE OF FIELD IN BYTES
         SELECT;
          WHEN  T(Y)  =  'A';  // ALPHA DATA
           K = ' ';
           K1 = 1;
           K2 = Q(Y);
          WHEN  T(Y)  =  'F';  // FLOAT
           K  = '0';
           K1 =  1;
           K2 = L(Y);
          OTHER;
           K  = '0';
           K1 =  1;
           K2 = C(Y);
         ENDSL;


       // IF WHOLE KEY INIT WAS REQUESTED BYPASS THE EXTRACT
           IF  INZ  = '1' ;
             KW  = *BLANK;
             EXSR      @PCKMOV;
             ITER;
           ENDIF;

          X  =  1;

          DOW  @LOOP = @LOOP;

       //  NXTSBA
          X  = %LOOKUP(SBA : ID : X );
           IF X = 0;
             LEAVE;
           ENDIF;

       // IS THIS THE FIELD?  CHECK THE BUFFER ADDRESS
         X = X +1;
         IF   B(Y)  <>  %SUBST(IDA : X :2);
          ITER;
         ENDIF;

       //  FOUND A MTD FOR THIS FIELD
         X =  X + 2;

       //  CHECK IF FIELD WAS CLEARED ONLY
         IF  ID(X) = SBA;
             EXSR      @PCKMOV;
             LEAVE ;
         ENDIF;

       //  IF FIELD HAS DECIMALS BUMP X
          IF (T(Y) = 'S' OR T(Y) = 'P' OR T(Y) = 'B') AND
              P(Y) > 0;
              X = X + 1;
          ENDIF;

       //   CHECK IF ONLY BLANKS RETURNED
         IF     %SUBST(IDA : X :K2) = *BLANKS;
             EXSR      @PCKMOV;
             LEAVE;
         ENDIF;

       // EXTRACT THE DATA FROM THE INCOMING STRING
         X1  = X;
         FOR X2  =  1 TO  K2 ;

           IF ID(X1) < ' ';
       // TRAP NULLS CAUSED BY FLD EXIT
             EXSR      @PCKMOV;
             LEAVE;
           ENDIF;

         K(X2)  =  ID(X1);
         X1     =  X1 +1;
         ENDFOR;

        // CONSTRUCT THE ACTUAL KEY WITH PACKED DATA IF REQUIRED
        // INTO ARRAY KW
          EXSR      @PCKMOV;
          LEAVE;
         ENDDO;

         ENDFOR;

         //
          KEYA  = KW;
          CLEAR KW;
        ENDSR ;

       //   @@@@@@@  @CVTRRN  @@@@@@@@@@@@@@@@@@@@@@@@

          BEGSR   @CVTRRN;

        //   RRN

           NUM11 = 0;

          DOW  @LOOP = @LOOP;  //  NOT REALLY A LOOP(SIMULATES GOTO)

       // GET THE FIRST SBA
          X = 1;
          X  = %LOOKUP(SBA : ID : X );
           IF X = 0;
           LEAVE;
           ENDIF;

       // CHECK THE BUFFER ADDRESS MATCHES THE EXPECTED FIELD
         X = X +1;
         IF   B(1)  <>  %SUBST(IDA : X :2);
          ITER;
         ENDIF;

       //  FOUND A MTD FOR RRN  FIELD
         X = X +2;

       //CHECK IF FIELD WAS CLEARED ONLY
         IF  ID(X) = SBA;
             LEAVE;
         ENDIF;

       //   CHECK IF ONLY BLANKS RETURNED
         IF     %SUBST(IDA : X :11) = *BLANKS;
             LEAVE;
         ENDIF;


         //  WRK11  OVERLAYS NUM11
         WRK11 = %SUBST(IDA : X :11);

         LEAVE;
         ENDDO;


         RRNA = NUM11;
         IF RRNA < 0;
         RRNA =  1;
         ENDIF;
         RRNI = RRNA;

         ENDSR;

       //   @@@@@@@  @PCKMOV  @@@@@@@@@@@@@@@@@@@@@@@@

         BEGSR  @PCKMOV;
       //
       //   CONVERT  KEY DATA
       //   SET START POSN IN KEY USING OFFSET IN R
          X1 = %LOOKUP(N(Y) : N );
          W = R(X1) + 1;

        // ALPHA
          IF  T(Y) = 'A';
           X1  = 1;
           FOR  Z = W   TO W + Q(Y);
             %SUBST(KW : Z : 1) =  K(X1);
             X1 = X1 + 1;
           ENDFOR;
          ENDIF;

        // NUMERIC FIELD
        // RIGHT  ADJUST NUMERIC DATA ,STRIP - . ,CONVERT BLANKS
          IF (T(Y) = 'S' OR T(Y) = 'P' OR T(Y) = 'B');
          NU = '0';

          Z1 = 60;
          FOR Z  =  K2  DOWNTO K1;

          IF K(Z) = '.' OR K(Z) = '-' OR K(Z) = '$';
          ITER;
          ENDIF;

          IF K(Z) = ' ' ;
           NU(Z1) = '0';
          ELSE;
           NU(Z1) = K(Z);
          ENDIF;

            Z1 = Z1 -1;
          ENDFOR;

          ENDIF;

       // SIGNED FIELDS  (END POSN = OFFSET + SIZE)
        IF T(Y)  = 'S';
           NUS = 0;
           FOR VX = 1 TO 60;
             NUSA = %TRIM(NUSA) + NU(VX);
           ENDFOR;
         %SUBST(KW : W : Q(Y)) = %SUBST(NUSA: 61 -Q(Y));

        ENDIF;

       //  PACKED FIELDS
          IF     T(Y)  =  'P';
           NUSA= *BLANKS;
           FOR VX = 1 TO 60;
             NUSA = %TRIM(NUSA) + NU(VX);
           ENDFOR;
           NUP    = %DEC(NUSA : 60 : 0);

         %SUBST(KW : W : Q(Y))   =   %SUBST(NUPA: 61 -Q(Y));

        ENDIF;

       //  BINARY FIELDS
        IF   T(Y) =  'B';

         IF  Q(Y) = 2 ;
           BY2  = NU(1) + NU(2);
           %SUBST(KW : W : 2)   =   BY2;
         ENDIF;

         IF  Q(Y) = 4 ;
           BY4  = NU(1) + NU(2) + NU(3) + NU(4);
           %SUBST(KW : W : 4)   =   BY4;
         ENDIF;

        ENDIF;

       ENDSR;



        //@@@@@@@@@@@@@@@@@  @GETF   @@@@@@@@@@@@@@@@@
           BEGSR  @GETF;


         lenb = 32048;

       //   GET A DATA RECORD
          IF  (*INU1);
           IF  AID  = '1' OR AID  = X36  OR
               AID  = X39 OR AID  = X3B  ;



      //Position to the  record
        fb_p = *NULL;

        if KEYA =  *blank;

      //Position to the first record
           opts  = %BITOR(#FIRST  :#DATA_ONLY:#NO_LOCK) ;
           fb_p = Rlocate(in_p : key_p : 800 : opts  ) ;
             ErrMsg = %str(strerror(errno));
           else;
           keysv = KEYA;
           opts  = %BITOR(#KEY_LE :#DATA_ONLY:#NO_LOCK) ;
           len   = keyln;
           fb_p = Rlocate(in_p : keysv_p : len  : opts );
             ErrMsg = %str(strerror(errno));
         endif;

           fb_p = Rreads(in_p  : buf_p : lenb : opts    );
             ErrMsg = %str(strerror(errno));
           data = record;

           // Get NULL byte MAP
             clear Wnull;

              if xn.in_null_map <> *NULL;
              null_wrk_p =  xn.in_null_map ;
              for j = 0 to numfld;
                  null_wrk_p =    null_wrk_p + j ;
                 h(j+1) =   null_wrk;
              endfor;
              endif;

           key_p = fb.R_key;
           keysv = key;

           ENDIF;


           IF  AID  = '4';
            If rrn = 0;
            // As no rcd is read yet Position to the first record
           opts  = %BITOR(#FIRST  :#DATA_ONLY:#NO_LOCK) ;
           fb_p = Rlocate(in_p : key_p : 800 : opts  ) ;
             ErrMsg = %str(strerror(errno));
           fb_p = Rreads(in_p  : buf_p : lenb : #NO_LOCK);
             ErrMsg = %str(strerror(errno));
              else;
           fb_p = Rreadp(in_p  : buf_p : lenb : #NO_LOCK);
             ErrMsg = %str(strerror(errno));
            endif;

           data = record;
           key_p = fb.R_key;
           keysv = key;
           ENDIF;

           IF  AID  = '5';
           If rrn = 0;
            // As no rcd is read yet Position to the first record
           opts  = %BITOR(#FIRST  :#DATA_ONLY:#NO_LOCK) ;
           fb_p = Rlocate(in_p : key_p : 800 : opts  ) ;
             ErrMsg = %str(strerror(errno));
           fb_p = Rreads(in_p  : buf_p : lenb : #NO_LOCK);
             ErrMsg = %str(strerror(errno));
              else;
                fb_p = Rreadn(in_p  : buf_p : lenb : #NO_LOCK);
                ErrMsg = %str(strerror(errno));

           endif;
           data = record;
           key_p = fb.R_key;
           keysv = key;

           ENDIF;


            Select;
            when errno = 0;
            when errno = 3003;
            other;
         // IF  %ERROR;
         //  SETLL(E) KEYA  INPUTK;
         //  READ(E)       INPUTK;

           opts  = %BITOR(#KEY_LE :#DATA_ONLY:#NO_LOCK) ;
           len   = keyln;
           keysv = keya;
           fb_p = Rlocate(in_p : keysv_p : len  : opts );
             ErrMsg = %str(strerror(errno));
           fb_p = Rreadn(in_p  : buf_p : lenb : #NO_LOCK);
             ErrMsg = %str(strerror(errno));
           data = record;

             MX = 7;
                         EXSR      @ERROR;
                         EXSR      @PUTF ;
                         EXSR      @KEYIN;
         // ENDIF;
            Endsl;

             KEYA = KEY;


             CLEAR KW;
             KW   = KEY;

          ENDIF;

        IF  (*INU2);
         IF  AID  = '1';

      //Position to the  record
        fb_p = *NULL;

        if RRNA <=  *zero;

      //Position to the first record
           opts  = %BITOR(#RRN_EQ  :#DATA_ONLY:#NO_LOCK) ;
           fb_p = Rlocate(in_p : key_p : 1 : opts  ) ;
             ErrMsg = %str(strerror(errno));

             RRNA = 1;
             RRNI = 1;
           else;

           opts  = %BITOR(#RRN_EQ :#DATA_ONLY:#NO_LOCK) ;

           fb_p = Rlocate(in_p : keysv_p : RRNI  : opts );
             ErrMsg = %str(strerror(errno));
         endif;

           fb_p = Rreads(in_p  : buf_p : lenb : opts    );
             ErrMsg = %str(strerror(errno));
           data = record;

         ENDIF;




           IF  AID  = X36 and RRNI >= 0;
       //    CHAIN(E)  RRNA   INPUTR;
             opts  = %BITOR(#RRN_EQ :#DATA_ONLY:#NO_LOCK) ;

             fb_p = Rlocate(in_p : keysv_p : RRNI  : opts );
             ErrMsg = %str(strerror(errno));
             fb_p = Rreads(in_p  : buf_p : lenb : opts    );
             ErrMsg = %str(strerror(errno));
           data = record;
           ENDIF;

           IF  AID  = '4' and RRNI >= 0;
       //    READP(E)   INPUTR;
              opts  = %BITOR(#PREVIOUS:#DATA_ONLY:#NO_LOCK) ;

             fb_p = Rlocate(in_p : keysv_p : RRNI  : opts );
             ErrMsg = %str(strerror(errno));
       // trap BOF
             if FB.R_NUM_BYTES <> -1 ;
              fb_p = Rreads(in_p  : buf_p : lenb : opts    );
              ErrMsg = %str(strerror(errno));
             endif;
           data = record;
           ENDIF;

           IF  (AID  = '5' OR AID = X3B) and RRNI >= 0;
       //    READ(E)   INPUTR;
             opts  = %BITOR(#NEXT:#DATA_ONLY:#NO_LOCK) ;

             fb_p = Rlocate(in_p : keysv_p : RRNI  : opts );
             ErrMsg = %str(strerror(errno));

       // trap EOF
             if FB.R_NUM_BYTES <> -1 ;
              fb_p = Rreads(in_p  : buf_p : lenb : opts    );
              ErrMsg = %str(strerror(errno));
             endif;
           data = record;


           ENDIF;

           IF  AID  = X39  and RRNI >= 0 ;
       //    SETLL(E) *HIVAL INPUTR;
       //    READP(E)   INPUTR;
             opts  = %BITOR(#LAST:#DATA_ONLY:#NO_LOCK) ;

             fb_p = Rlocate(in_p : keysv_p : RRNI  : opts );
             ErrMsg = %str(strerror(errno));
             fb_p = Rreads(in_p  : buf_p : lenb : opts    );
             ErrMsg = %str(strerror(errno));
           data = record;


           ENDIF;

           IF %ERROR;
       //    CHAIN  1  INPUTR;
             //Position to the first record
           opts  = %BITOR(#RRN_EQ  :#DATA_ONLY:#NO_LOCK) ;
           fb_p = Rlocate(in_p : key_p : 1 : opts  ) ;
             ErrMsg = %str(strerror(errno));

             fb_p = Rreads(in_p  : buf_p : lenb : opts    );
             ErrMsg = %str(strerror(errno));
             data = record;
             RRNA = 1;
             RRNI = 1;

             MX = 7;
             EXSR      @ERROR;
             EXSR      @PUTF ;
             EXSR      @KEYIN;
           ENDIF;
          ENDIF;

          ENDSR;


        //@@@@@@@@@@@@@@@@@  @PUTF   @@@@@@@@@@@@@@@@@
          BEGSR  @PUTF;

                RRN = FB.R_RRN;
            // SELECT;
            //  WHEN  *INU1;
            //   RRN = RN1;
            //  WHEN  *INU2;
            //   RRN = RN2;
            // ENDSL;
        // IF GOT RECORDS WRITE DATA TO THE DISPLAY

             NEWRU  = '1';
             WRTRRN = '1';
            RU    = *ALLX'00';
            CLEAR  RU;        //  initialise Request Unit  255 bytes max

          IF RRN > 0    ;
            FOR  XX = 1 TO      NUMFKY; //NUMBER OF DATA ELEMENTS (FLD AND KEY)

             IF NEWRU = '1';
              NEWRU  = '0';
              RU   = ESC + WTD + X20 + X00;
             ENDIF;

             IF WRTRRN = '1';
              WRTRRN = '0';
              RU  = RU + SBA + RBA ;
              RU = RU + %TRIM(%EDITC(RRN:'Z'));
             ENDIF;

        // BUFFER ADDRESS
             RU  = RU + SBA + B(XX);

        //  PROCESS ALPHA DATA TYPE
             IF  T(XX) = 'A'  OR T(XX) = 'T'  OR T(XX) = 'Z' OR
                 T(XX) = 'L';

              STRX = S(XX);
              ENDX = E(XX);

              IF V(XX) = 'Y';  //VARYING
               VX   = S(XX);
               HX2   = D(VX) + D(VX+1);
               STRX  = S(XX) + 2 ;
               ENDX  = S(XX) + BIN;
              ENDIF;

               FOR Y = STRX  TO ENDX ;
                IF D(Y) >= ' ';
                 RU = RU + D(Y);
                ELSE;
                 RU = RU + X1F ;  //IF NOT DISPLAYABLE REPLACE WITH X'1F'
                ENDIF;
               ENDFOR;
             ENDIF;

        //  PROCESS SIGNED DATA TYPE (not the RRN field)
             IF  T(XX) = 'S' and KY(XX) <> '3';
               NUSA =  *ALL'0';
               WRV  =  *ALLX'00';
               CLEAR WRV;
               FOR Y = S(XX) TO E(XX);
                IF D(Y) >= XD0;
                 WRV    =  WRV + D(Y);
                ENDIF;
               ENDFOR;
               EVAL  NUSA = %SUBST(NUSA : 1 : 60 - %LEN(WRV)) + WRV;
               CLEAR WRU;
               WRU = %TRIM(WRU) + %EDITW(NUS :WRSWRD);
               IF  P(XX) > 0;
                RU  = RU  +
                     %SUBST(WRU :61-C(XX): C(XX)-P(XX)) + '.' +
                     %SUBST(WRU :61-P(XX))    ;
               ELSE;
                RU  = RU  +
                     %SUBST(WRU :61-C(XX));
               ENDIF;
             ENDIF;


        //  PROCESS SIGNED DATA TYPE (the RRN field)
             IF  T(XX) = 'S' and KY(XX) =  '3';
           // RRN = RN2;
              RU = RU + %TRIM(%EDITC(RRN:'X'));
             ENDIF;

        //  PROCESS PACKED DATA TYPE
             IF  T(XX) = 'P';
               NUPA =  *ALLX'00';
               WRV  =  *ALLX'00';
               CLEAR WRV;
               FOR Y = S(XX) TO E(XX);
                 WRV    =  WRV + D(Y);
               ENDFOR;

               IF   %BITAND(D(E(XX)) :X0F) = X0F OR
                    %BITAND(D(E(XX)) :X0D) = X0D;

                EVAL  NUPA = %SUBST(NUPA : 1 : 60 - %LEN(WRV)) + WRV;
                CLEAR WRX;
                WRX = %TRIM(WRX) + %EDITW(NUP :WRXWRD);
                IF  P(XX) > 0;
                 RU  = RU  +
                      %SUBST(WRX :64-C(XX): C(XX)-P(XX)) + '.' +
                      %SUBST(WRX :64-P(XX))    ;
                ELSE;
                 RU  = RU  +
                      %SUBST(WRX :64-C(XX));
                ENDIF;
               ELSE;
                 // PACKED FIELD IN ERROR
                RU = RU + X1F;
               ENDIF;

             ENDIF;

        //  PROCESS BINARY DATA TYPE
             IF  T(XX) = 'B';

             ST = S(XX);
              CLEAR NUSA;
              IF  Q(XX) = 2;
               BY2  = D(ST) + D(ST+1);
               NUS  = BIN2;
              ENDIF;
              IF  Q(XX) = 4;
               BY4  = D(ST) + D(ST+1)+ D(ST+2) + D(ST+3);
               NUS  = BIN4;
              ENDIF;

              WRU =  %EDITW(NUS :WRSWRD);
               IF  P(XX) > 0;
                RU  = RU  +
                     %SUBST(WRU :61-C(XX): C(XX)-P(XX)) + '.' +
                     %SUBST(WRU :61-P(XX))    ;
               ELSE;
                RU  = RU  +
                     %SUBST(WRU :61-C(XX));
               ENDIF;
             ENDIF;


        //  PROCESS FLOAT  DATA TYPE
             IF  T(XX) = 'F';

             ST = S(XX);

              IF  Q(XX) = 4;
               FL4   = D(ST) + D(ST+1)+ D(ST+2) + D(ST+3);
               FLT14 =  %EDITFLT(FLT4);
                RU  = RU  + FLT14;
              ENDIF;

              IF  Q(XX) = 8;
               FL8  = D(ST) + D(ST+1)+ D(ST+2) + D(ST+3) +
                      D(ST+4) + D(ST+5)+ D(ST+6) + D(ST+7);
               FLT23 =  %EDITFLT(FLT8);
                RU  = RU  + FLT23;
              ENDIF;

             ENDIF;


           //   SEND A REQUEST UNIT IF GOT ENOUGH DATA

             IF  %LEN(RU) + L(XX + 1) >= 200;
              RU   =  RU + X20;
              BIN  =  %LEN(RU);
              OUTLEN  =  HX2;
              INLEN   =  X000;
              FNC     =  SND;
              A       = RU;
              EXCEPT  DATAO;
              NEWRU  = '1';
              RU    = *ALLX'00';
              CLEAR  RU;
             ENDIF;

            ENDFOR;
          ENDIF;

             IF  %LEN(RU) > 5 AND %LEN(RU) < 250;
              RU   =  RU + X20;
              BIN  =  %LEN(RU);
              OUTLEN  =  HX2;
              INLEN   =  X000;
              FNC     =  SND;
              A       = RU;
              EXCEPT  DATAO;
             ENDIF;
          ENDSR;


         // @@@@@@@@@@@@@@@    ROWINC  @@@@@@@@@@@@@@@

        // INCREMENT THE ROW
          BEGSR     @ROWINC;
           ROW = ROW + 2;
           IF  ROW > 20;
             MX = 3;
           ENDIF;
          ENDSR;



         // @@@@@@@@@@@@@@@    GETFLD  @@@@@@@@@@@@@@@

        // LOAD FIELD DESCRIPTION ARRAYS
          BEGSR     @GETFLD;
          MX = 0;
          X  = 0;

          IF  (*INU2 = *ON);
           // IF NON KEYED ACCESS SET UP A FIELD TO SHOW THE RRN
             N(1) =  'RRN';
             T(1) =  'S'  ;
             C(1) =  11   ;
             P(1) =  0    ;
             S(1) =  0    ;
             E(1) =  0    ;
             L(1) =  12   ;
             I(1) = X4F06 ;
             KY(1)= '3'   ;
             X    = 1     ;
          ENDIF;

          SCRST = *BLANK;
          SCRSTN = *BLANK;

          LVL  = %DEC(SCNLVL : 5:0);

         TEXT500 = SCNLV ;
         LV      = LVW;

         IF  LVL <> 0;
           SCRST = LV(LVL);
         ENDIF;

          SETLL 1 QWHDRFFD ;

          DOW  @LOOP  = @LOOP;
        //  REREAD  TAG
          READ    QWHDRFFD;
           IF %EOF;
            LEAVE;
           ENDIF;

        //  SELECT OR OMIT
           IF  ALL  <> '1';
           IF  ALL  =  'S' AND WHDFTL = 0; // USING WHDFTL FOR KEY FIELDS
             IF   WHFIOB  <>   'S';
              ITER;
             ENDIF;
           ENDIF;
           IF  ALL  =  'O' AND WHDFTL = 0; // USING WHDFTL FOR KEY FIELDS
             IF   WHFIOB   =   'O';
              ITER;
             ENDIF;
           ENDIF;
           ENDIF;

        //  FIND THE FIRST FIELD TO BE SHOWN (FOR MULTI PAGE FORMATS)
           IF  WHDFTL  <> 0 ;
             ELSE;
             IF SCRST <> ' ' AND SCRSTN = ' ';
               IF WHFLDE =  SCRST;
                 SCRSTN = '1';    //  FOUND THE START
               ELSE;
                 ITER;
               ENDIF;
             ENDIF;
           ENDIF;


          X =  X  + 1;
        // CHECK FOR KEY FIELDS,WILL BE USED TO PLACE THEM IN FRONT
          IF  WHDFTL  <>   0;
              KY(X) = '1';
              WX    = WHDFTL ;
              KE(WX) = WHFLDE;
              IF   NUMKEY <  WHDFTL;
                NUMKEY = WHDFTL;
              ENDIF;
          ENDIF;

             N(X) =  WHFLDE ;               //    NAME
             T(X) =  WHFLDT ;               //    TYPE
             V(X) =  WHVARL ;               //    VARYING
             C(X) =  WHFLDD ;               //    DEC DIGITS
             P(X) =  WHFLDP ;               //    DEC PREC
             S(X) =  WHFOBO ;               //    START
             Q(X) =  WHFLDB ;               //    BTYES
             E(X) =  WHFOBO + WHFLDB -1 ;   //   END

             IF T(X) =  'F' ;               //    FLOAT

               I(X) = FFA1 + FFA2;          //   SCRN FIELD FORMAT ALPHA
               L(X)   = 14;
              IF Q(X) = 8;
               L(X)   = 23;
              ENDIF;

             ELSE;
              IF  WHFLDD  <> 0 ;
               IF  WHFLDP  <> 0 ;
                 L(X) =  WHFLDD +  2  ;      //   LENGTH
               ELSE;
                 L(X) =  WHFLDD +  1  ;      //   LENGTH
               ENDIF;

                 I(X) = FFN1 + FFN2;         //   SCRN FIELD FORMAT NUMERIC

              ELSE;
                 L(X) =    WHFLDB  ;
                 I(X) = FFA1 + FFA2;         //   SCRN FIELD FORMAT ALPHA
              ENDIF;
             ENDIF;

        ENDDO;
        //  NUMBER OF FIELDS
         NUMFLD = X ;

       //  MAKE ROOM FOR KEYS
           IF   NUMKEY  >   0 ;
           X1  = NUMKEY  + NUMFLD;

           FOR  X =  NUMFLD DOWNTO 1;
              KY(X1) = KY(X) ;
              L(X1)  = L(X)  ;
              I(X1)  = I(X)  ;
              N(X1)  = N(X)  ;
              T(X1)  = T(X)  ;
              V(X1)  = V(X)  ;
              C(X1)  = C(X)  ;
              P(X1)  = P(X)  ;
              S(X1)  = S(X)  ;
              E(X1)  = E(X)  ;
              Q(X1)  = Q(X)  ;
              X1     = X1 - 1;
           ENDFOR;

          //  PUT KEY FIELDS AT TOP
          OFF  = 0;
          FOR  X =  1 TO NUMKEY;
          X1 = %LOOKUP(KE(X) : N : NUMKEY+1);

          KY(X) = '2';
          L(X)  = L(X1);
          I(X)  = I(X1);  // FIELD FMT
           SELECT;                // INPUT ENABLE
            WHEN  I(X) = X6000;
                  I(X) = X4800;
            WHEN  I(X) = X6706;
                  I(X) = X4F06;
           ENDSL;
            N(X) =  N(X1);
            T(X) =  T(X1);
            V(X) =  V(X1);
            C(X) =  C(X1);
            P(X) =  P(X1);
            S(X) =  S(X1);
            E(X) =  E(X1);
            Q(X) =  Q(X1);
            R(X) =  OFF;
            OFF  =  OFF + Q(X1);
          ENDFOR;

        ENDIF;
       //  NUMBER OF FIELDS AND KEYS
        NUMFKY = NUMFLD  +  NUMKEY;

        ENDSR;


         // @@@@@@@@@@@@@@@    GETADD  @@@@@@@@@@@@@@@

        // LOAD FIELD BUFFER ADDRESSES
          BEGSR     @GETADD;
          MX = 0;
          X  = 0;
          ROW = 3;
          COL = 1;

          FOR X = 1 TO NUMFKY;

        // IF FINISHED WITH THE KEY FIELDS
        //  INC  ROW FOR 1ST DATA FIELD
          IF KEYSOK = ' ' ;
           IF KY(X) = ' ' OR KY(X) = '1';
             KEYSOK = '1' ;
             ROW    = ROW + 2;
             COL    = 1;
           ENDIF;
          ENDIF;

        //  SET THE BUFFER ADD ON THE LARGER OF THE FIELD TEXT OR THE FIELD SIZE
           LENDSC  = %LEN(%TRIM(N(X)));
           LENWRK  =  L(X);
           IF LENDSC > L(X);
             LENWRK = LENDSC;
           ENDIF;
             LENWRK = LENWRK + 2;

        //   TRAP FIELDS THAT OVERFLOW
             ROW  = ROW  + XROW;
             XROW = %DIV(LENWRK : 80);

             IF (COL + LENWRK) > 78;
              EXSR @ROWINC;
                IF MX = 3;
                 X= X-1;
                 NUMFKY = X;
                 LEAVE;
                ENDIF;
              COL = 1;
             ENDIF;

        // INC COL. FOR FIELD START
           CLEAR  B(X);
           BIN  = ROW;
           B(X) =  %TRIM(B(X)) + HX1;
           BIN  = COL + 1;
           B(X) =  %TRIM(B(X)) + HX1;

        // INC COL. FOR NEXT FIELD
        COL = COL + LENWRK;
             IF COL > 78;
              EXSR @ROWINC;
                IF MX = 3;     // NO ROOM FOR THE FIELD
                 X= X-1;
                 NUMFKY = X;
                 LEAVE;
                ENDIF;
              COL = 1;
             ENDIF;

          ENDFOR;

         //  FIELD LEVEL
          LVX      = LVL + 1;
          LV(LVX)  = N(X);

        ENDSR;


         // @@@@@@@@@@@@@@@    PUTHED  @@@@@@@@@@@@@@@

        //  PUT FIELD HEADINGS
          BEGSR     @PUTHED;


            NEWRU  = '1';

            RU    = *ALLX'00';
            CLEAR  RU;                  //  initialise Request Unit  255 bytes m
            FOR  XX = 1 TO      NUMFKY; //NUMBER OF DATA ELEMENTS (FLD AND KEY)

             IF NEWRU = '1';
              NEWRU  = '0';
              RU  = ESC + WTD + X20 + X00;
             ENDIF;

             RU = RU + SBA;
             BIN = 0;
               // CONVERT DATA BUFADR TO HEADING BUFADR
             HX1 = %SUBST(B(XX) :1:1);
             BIN = BIN - 1;
             RU  = RU + HX1;

             IF  REHEAD = '1'; // ON REDISPLAY OVERRIDE THE ATTR
               BIN = 0;
               HX1 = %SUBST(B(XX) :2:1);
               BIN = BIN -1 ;
               RU  = RU + HX1;
             ELSE;
               RU  = RU + %SUBST(B(XX) :2);
             ENDIF;

             RU = RU + ATC ;

        //  LONG NUMBER FIELDS ,RIGHT ADJUST THE FIELD HEADINGS
             LENDSC  = %LEN(%TRIM(N(XX)));
            IF  T(XX) <> 'A' AND  LENDSC <  (L(XX) -1);
             FOR Y = 1 TO (L(XX) -(LENDSC +1));
              RU = RU + ' ';
             ENDFOR;
            ENDIF;

             RU = RU + %TRIM(N(XX));

              IF %LEN(RU) >= 200;
               BIN    = %LEN(RU);
               OUTLEN = HX2;
               INLEN  = X000;
               FNC    = SND;
               A      = RU;
               EXCEPT DATAO;
               NEWRU  = '1';
               RU    = *ALLX'00';
               CLEAR  RU;
              ENDIF;

            ENDFOR;

              IF %LEN(RU) >  5 AND %LEN(RU) <  200;
               BIN    = %LEN(RU);
               OUTLEN = HX2;
               INLEN  = X000;
               FNC    = SND;
               A      = RU;
               EXCEPT DATAO;
              ENDIF;

           IF REHEAD <> '1';
        //  FORMAT FIELDS


            NEWRU  = '1';
            RU    = *ALLX'00';
            CLEAR  RU;                  //  initialise Request Unit  255 bytes m
            FOR  XX = 1 TO      NUMFKY; //NUMBER OF DATA ELEMENTS (FLD AND KEY)

             IF NEWRU = '1';
              NEWRU  = '0';
              RU   = ESC + WTD + X20 + X00;
             ENDIF;

             RU = RU + SBA +B(XX)+SF + I(XX);

             IF KY(XX) = '1' OR KY(XX) = '2' OR KY(XX) = '3';
               RU = RU + X25;
             ELSE;
               RU = RU + X26;
             ENDIF;

             BIN =  L(XX);
             RU  = RU + HX2;

          // LENGTH OF INPUT FIELDS
             LENF  = LENF + L(XX) + 3;


              IF %LEN(RU) >= 200;
               BIN    = %LEN(RU);
               OUTLEN = HX2;
               INLEN  = X000;
               FNC    = SND;
               A      = RU;
               EXCEPT DATAO;
               NEWRU  = '1';
               RU    = *ALLX'00';
               CLEAR  RU;
              ENDIF;

           ENDFOR;

       //   PUT LAST R/U
              IF %LEN(RU) >  5 AND %LEN(RU) <  200;
               BIN    = %LEN(RU);
               OUTLEN = HX2;
               INLEN  = X000;
               FNC    = SND;
               A      = RU;
               EXCEPT DATAO;
              ENDIF;

        //INC BUFFER ADDRESS FOR ALL FIELDS FOR DATA PUT
            FOR  XP = 1 TO      NUMFKY; //NUMBER OF DATA ELEMENTS (FLD AND KEY)
             HX2   = B(XP);
             BIN   = BIN + 1;
             B(XP) = HX2;
            ENDFOR;
           ENDIF;

        ENDSR;

       //   @@@@@@@   INIT   @@@@@@@@@@@@@@@@@@@@@@@@@
          BEGSR         @INIT;

        CLEAR  KW;

        //  UPDATE
           IF  UPDF  = 'Y';
                FFA1 = X40;
                FFN1 = X47;
           ELSE;
                FFA1 = X60;
                FFN1 = X67;
           ENDIF;

        // SET UP FILE INFORMATION  CAME FROM INFDS


        //   SELECT;
        //   WHEN  *INU1 = '1';
        //         FILE  =  F1 ;
        //         LIB   =  L1 ;
        //         MBR   =  M1 ;
        //         RCDL  =  R1 ;
        //         ACCTP =  A1 ;
        //   WHEN  *INU2 = '1';
        //         FILE  =  F2 ;
        //         LIB   =  L2 ;
        //         MBR   =  M2 ;
        //         RCDL  =  R2 ;
        //         ACCTP =  A2 ;
        //   ENDSL;

            RLEN    =   RCDL  ;
            RLENTH  =   %EDITC(RLEN: 'X') ;
            LENF    =   0     ;


        // Control commands and data are constructed into RUs Request UNITS
        // Each RU is 256 bytes max size.
        // Construct and send as many RUs as needed to format the display.
            RU    = *ALLX'00';
            CLEAR  RU;        //  initialise Request Unit  255 bytes max
            RU   = CLRWTD ;
          //set up the screen headings
            BIN = 1;    // set ROW to 1
            RW  = HX1;
            BIN = 2;    // set COL to 2
            CL  = HX1;
            RU  = RU + SBA + RW + CL + X22 + %TRIM(LIB) + '/' + %TRIM(FILE);
            RU  = RU + ' Mbr ' + %TRIM(MBR) + ' Rcdl ' + %EDITC(RLEN   : 'Z') ;
            RU  = RU + ' RRN '  ;
            BIN = %len(RU) -4;
            RBA = RW + HX1 ;   // address of the RRN field
            RU  = RU + SBA + RBA + '          ';

       // FUNCTION KEYS
            BIN  = 23;
            RW  = HX1;
            BIN  = 02;
            CL  = HX1;
            IF  UPDF = 'Y';   //  UPDATE IS ON
             RU  = RU + SBA + RW + CL + %TRIM(CNS(2));
            ELSE;
             RU  = RU + SBA + RW + CL + %TRIM(CNS(1));
            ENDIF;

        //  THIS IS A SEND ONLY FUNCTION
           FNC     = SND;
           CLEAR A;
           A       = RU;
           BIN2    = %LEN(RU);
           OUTLEN  = BY2;
           INLEN   = x000;

           EXCEPT    DATAO;

        ENDSR;


       //   @@@@@@@   KEYIN  @@@@@@@@@@@@@@@@@@@@@@@@@
         BEGSR   @KEYIN;
       // ISSUE A READ FROM DISPLAY
           FNC = SNR;
           BIN2   = 8;
           OUTLEN = BY2;
           IPL = LENF + 34;
           BIN2   = IPL;
           INLEN  = BY2;

          // SET FRR INDICATORS TO CONTROL BUFFER OVERFLOW
           FOR X =  1 TO  9;
             IF IPL  >  ( X*80 +3);
              *IN(X+19) = *ON;
             ENDIF;
           ENDFOR;

         RU    = *ALLX'00';
         CLEAR  RU;
         RU   = RDDSP;
         A    = RU;

         EXCEPT DATAI;
         ENDSR;

       //   @@@@@@@   ERROR  @@@@@@@@@@@@@@@@@@@@@@@@@
         BEGSR    @ERROR;

       // SETUP PUT ERROR MESSAGE X'21'
         RU    = *ALLX'00';
         CLEAR RU;

         FNC    =  SNR;
         BIN    = 42;
         OUTLEN = HX2;
         BIN    = LENF + 34;
         IPL    = BIN;
         INLEN  = HX2;

         FOR X         = 1 TO 9;
          IF IPL       > (X * 80 +3) ;
           *IN(X + 19) = *ON;          // SETON FFR 20 - 29 FOR INPUT
          ENDIF;
         ENDFOR;

         RU = ESC + WER + IC + B(1) + ATC + MSG(MX);
         RU = RU + ESC + RDM + X40+ X00;

         A  = RU;
         EXCEPT    DATAI;
         RU    = *ALLX'00';
         CLEAR RU;
         ENDSR;


       //   @@@@@@@    HXDSP @@@@@@@@@@@@@@@@@@@@@@@@@
         BEGSR   @HXDSP;

           RU    = *ALLX'00';
           CLEAR RU;
           Y = %LOOKUPLE( CURLOC : B );
          //
          RU = ESC + WTD + X20 + X00 + SBA;
          BIN = 0;
          HX1 = %SUBST(B(Y) :1:1);
          BIN = BIN - 1;
          RU  = RU + HX1;
          RU  = RU + %SUBST(B(Y) :2:1);

           FOR X = S(Y) TO E(Y);
             BIN = 0;
             HX1 = D(X);
             HX1 = %BITAND(HX1  : XF0);
             Z   = BIN / 16 + 1;
             RU  = RU + CRS(Z);
           ENDFOR;

             RU  = RU + X20;

             RU  = RU + SBA + B(Y);
           FOR X = S(Y) TO E(Y);
             BIN = 0;
             HX1 = D(X);
             HX1 = %BITAND(HX1  : X0F);
             Z   = BIN  + 1;
             RU  = RU + CRS(Z);
           ENDFOR;


          BIN    = %LEN(RU);
          OUTLEN = HX2;
          INLEN  = X000;
          FNC    = SND;
          A       = RU;
          EXCEPT DATAO;
          RU    = *ALLX'00';
          CLEAR  RU;


          EXSR      @KEYIN;
          READ      DSPUDDS;


       //   CLEAR HEADINGS
            RU    = *ALLX'00';
            CLEAR RU;

         RU   = RU + ESC + WTD + X20 + X00 + SBA;
         HX1  = %SUBST(B(Y) :1:1) ;
         BIN  = BIN - 1;
         RU   = RU + HX1 + %SUBST(B(Y):2:1);
          FOR X = S(Y) TO E(Y);
           RU = RU + ' ';
          ENDFOR;
         RU = RU + ' ';

         BIN    = %LEN(RU);
         OUTLEN = HX2;
         INLEN  = X000;
         FNC    = SND;
         A      = RU;
         EXCEPT    DATAO;
         RU    = *ALLX'00';
         CLEAR  RU;

         ENDSR;



       //   @@@@@@@    UPD   @@@@@@@@@@@@@@@@@@@@@@@@@
          BEGSR  @UPD;

        // CONVERT  DATA  FOR OUTPUT

        //  FOR EACH  FIELD, CHECK IF FIELD WAS MODIFIED, AND IF SO MOVE
        // THE MODIFIED DATA INTO THE OUTPUT ARRAY
         K1 = 0;
         K2 = 0;
         W  = 1;
         CGKY = *BLANK;  // KEY CHANGED
         KW   = KEYA;

           FOR  Y  = 1  TO NUMFKY ;

            IF KY(Y) > '1';
             ITER;
            ENDIF;


       //  MOVE A KEY FIELDS DATA FROM ID ARRAY (SCREEN) TO K ARRAY

       //  GET SIZE OF FIELD IN BYTES
         SELECT;
          WHEN  T(Y)  =  'A';  // ALPHA DATA
           K = ' ';
           K1 = 1;
           K2 = Q(Y);
          WHEN  T(Y)  =  'F';  // FLOAT
           K  = '0';
           K1 =  1;
           K2 = L(Y);
          OTHER;
           K  = '0';
           K1 =  1;
           K2 = C(Y);
         ENDSL;

          X  =  1;

           DOW  @LOOP = @LOOP;

       //  NXTSBA
           X  = %LOOKUP(SBA : ID : X );
           IF X = 0;
             LEAVE;
           ENDIF;

       // IS THIS THE FIELD?  CHECK THE BUFFER ADDRESS
         X = X +1;
         IF   B(Y)  <>  %SUBST(IDA : X :2);
          ITER;
         ENDIF;


       //  FOUND A MTD FOR THIS FIELD


         // CHECK IF FIELD WAS CLEARED ONLY
          DOW @LOOP = @LOOP; //  not a loop
         X =  X + 2;
         IF  ID(X) = SBA;
          LEAVE;
         ENDIF;

       //  IF FIELD HAS DECIMALS BUMP X
          IF (T(Y) = 'S' OR T(Y) = 'P' OR T(Y) = 'B') AND
              P(Y) > 0;
              X = X + 1;
          ENDIF;


       //   CHECK IF ONLY BLANKS RETURNED
          IF     %SUBST(IDA : X :K2) = *BLANKS;
              LEAVE;
          ENDIF;

        // MOVE DATA TO WORK ARRAY K
             X1 = X;
            FOR X2 = 1 TO K2;

             IF ID(X1) < ' ';
              LEAVE;
             ENDIF;

             K(X2) = ID(X1);
             X1 = X1 + 1;
            ENDFOR;

          LEAVE;
         ENDDO;

        // *  SET START POSN
          W =   S(Y);

         // ALPHA
          IF T(Y) =  'A'  and V(XX) <>  'Y';
           FOR Z  =  K1 to K2;
             D(W) =  K(Z);
             W    =  W + 1;
           ENDFOR;
          ENDIF;

        IF T(Y) =  'A' and  V(XX) = 'Y';  //VARYING

         //  the data start is in S(Y)
         //  the data is in array K
         //  get the length of the data cvt to bin and stick in pos 1 2
         //  put the rest in pos 3 onwards

              ENDIF;

        // NUMERIC FIELD
        // RIGHT  ADJUST NUMERIC DATA ,STRIP - . ,CONVERT BLANKS
          IF (T(Y) = 'S' OR T(Y) = 'P' OR T(Y) = 'B');
          NU = '0';

          Z1 = 60;
          FOR Z  =  K2  DOWNTO K1;

          IF K(Z) = '.' OR K(Z) = '-' OR K(Z) = '$';
          ITER;
          ENDIF;

          IF K(Z) = ' ' ;
           NU(Z1) = '0';
          ELSE;
           NU(Z1) = K(Z);
          ENDIF;

            Z1 = Z1 -1;
          ENDFOR;

          ENDIF;


       // SIGNED FIELDS  (END POSN = OFFSET + SIZE)
        IF T(Y)  = 'S';
           NUSA= *BLANKS;
           FOR VX = 1 TO 60;
             NUSA = %TRIM(NUSA) + NU(VX);
           ENDFOR;
         %SUBST(DATA  : W : Q(Y)) = %SUBST(NUSA: 61 -Q(Y));

        ENDIF;


       //  PACKED FIELDS
          IF     T(Y)  =  'P';
           NUSA= *BLANKS;
           FOR VX = 1 TO 60;
             NUSA = %TRIM(NUSA) + NU(VX);
           ENDFOR;
           NUP    = %DEC(NUSA : 60 : 0);

         %SUBST(DATA : W : Q(Y))   =   %SUBST(NUPA: 61 -Q(Y));
        ENDIF;

       //  BINARY FIELDS
        IF   T(Y) =  'B';

           NUSA= *BLANKS;
           FOR VX = 1 TO 60;
             NUSA = %TRIM(NUSA) + NU(VX);
           ENDFOR;
             NUC  = NUS;

         IF  Q(Y) = 2 ;
              NUMTOBIN  ( NUC : BAN2 : BAN4  : '2');
            %SUBST(DATA : W : 2)   =   BAN2;
         ENDIF;

         IF  Q(Y) = 4 ;
              NUMTOBIN  ( NUC : BAN2 : BAN4  : '4');
            %SUBST(DATA : W : 4)   =   BAN4;
         ENDIF;

        ENDIF;


       //  FLOAT FIELDS
        IF   T(Y) =  'F';

         IF  Q(Y) = 4;
           NUFA= *BLANKS;
           FOR VX = 1 TO 14;
             NUFA = %TRIM(NUFA) + K(VX);
           ENDFOR;

           result4 = %float(NUF1);
         %SUBST(DATA : W : 4)   =   NUFW4;

        ENDIF;


         IF  Q(Y) = 8;
           NUFA= *BLANKS;
           FOR VX = 1 TO 23;
             NUFA = %TRIM(NUFA) + K(VX);
           ENDFOR;

          result8 = %float(NUF);
          %SUBST(DATA : W : 8)   =   NUFW8;

        ENDIF;

        ENDIF;



         //  UPDATE KEY IF NECESSARY
         IF   KY(Y)  = '1';
            CGKY = '1';
            EXSR  @PCKMOV;
         ENDIF;


         ENDDO;
        ENDFOR;


          IF  CGKY = '1';
           KEYA = KW;
          ENDIF;

        ENDSR;


      /END-FREE



     ODSPUDDS   E            DATAO
     O                                           K3 'PUT'
     O                       OUTLEN               2
     O                       INLEN
     O                       FNC
     O                       A

     O          E            DATAI
     O                                           K3 'GET'
     O                       OUTLEN               2
     O                       INLEN
     O                       FNC
     O                       A

      //  C errno retreiver
     P errno           B
     D errno           PI            10I 0
     D p_errno         S               *
     D retval          S             10I 0 based(p_errno)
      /FREE

        p_errno = @__errno;
        return    retval;
      /END-FREE
     P                 E
**
0000 INVALID COMMAND KEY
0001  - A FIELD IS TOO LONG
0002  - TOO MANY FIELDS
0003  - ALPHAS IN PACKED KEY
0004  - MISSING ' IN PACKED KEY
0005  - MISSING DATA IN PCKD KEY
0006  - RECORD NOT FOUND
PRESS RESET TO CONTINUE
**
F1-HEX F2-Return F3-Exit F19-Prev_fld F20-More_fld
F1-HEX F2-Return F3-Exit F6-Update F9-Add F11-Del F19-Prev_fld F20-More_fld
**
0123456789ABCDEF

</pre>

## == DSPCHKF.CLLE ===

<pre>
 
/* CHECK FILE TYPE */

PGM (&DISF &TYPE &PHY &PHYLIB &ACCP)


DCL  &DISF   *CHAR 10
DCL  &TYPE   *CHAR 1
DCL  &ACCP   *CHAR 1
DCL  &PHY    *CHAR 10
DCL  &PHYLIB *CHAR 10
DCLF KF

             OVRDBF     FILE(KF) TOFILE(QTEMP/&DISF)
             OPNDBF     FILE(KF) OPTION(*INP)
             RCVF
             CHGVAR &TYPE &APFTYP
             CHGVAR &ACCP &APACCP

             IF (&TYPE *EQ 'L') DO
             CHGVAR &PHY &APBOF
             CHGVAR &PHYLIB &APBOL
             ENDDO

             CLOF       OPNID(KF)
ENDPGM

</pre>

## == DSPCRTWRK.CLLE===

<pre>
/* CALL BY DSPFFR TO CREATE WORK FILES */

PGM

DCL  &LIB *CHAR 10
DCL  &SRCF *CHAR 10

RTVDTAARA DTAARA(XDDSSRC *ALL)  RTNVAR(&SRCF)

DLTF  QTEMP/XXXXFILE
monmsg cpf0000
CRTPF      FILE(QTEMP/XXXXFILE) RCDLEN(80) OPTION(*NOLIST)

DSPFFD  FILE(QTEMP/XXXXFILE) OUTPUT(*OUTFILE) OUTFILE(QTEMP/FFD)
CLRPFM  QTEMP/FFD
DLTF   FILE(QTEMP/FFDL01)
MONMSG CPF0000

RTVMBRD FILE(&SRCF) RTNLIB(&LIB)
CRTLF FILE(QTEMP/FFDL01) SRCFILE(&LIB/&SRCF) SRCMBR(FFDL01) +
OPTION(*NOSRC *NOLIST)

DLTF   FILE(QTEMP/REL)
MONMSG CPF0000
DLTF   FILE(QTEMP/SEL)
MONMSG CPF0000
DLTF   FILE(QTEMP/DBR)
MONMSG CPF0000

DSPFD      FILE(QTEMP/FFD) TYPE(*ACCPTH) +
  OUTPUT(*OUTFILE) OUTFILE(QTEMP/REL) OUTMBR(*FIRST *ADD)

DSPFD FILE(QTEMP/FFDL01) TYPE(*SELECT) OUTPUT(*OUTFILE) OUTFILE(QTEMP/SEL)
CLRPFM FILE(QTEMP/REL)
CLRPFM FILE(QTEMP/SEL)

DLTF  QTEMP/XXXXFILE
monmsg cpf0000


ENDPGM

</pre>

## == DSPDVR.CLLE===

<pre>
/* CALLED BY DIS TO DRIVE SELECTION OF UDDS RPG PROGRAM */
/*  FILE DISPLAYER DRIVER  */
/*  SHOWS A LIST OF FIELDS IN A FILE , ALLOWS SELECTION OF FIELDS  */

/*  WHEN ALL THE FIELDS DONT FIT ON ONE SCREEN                 */
/*  THIS CONTAINS A LOOP SO THAT MORE FIELDS CAN BE DISPLAYED  */


PGM (&FILIB  &MBR &UPD &RST &RTN &FILE &LIB &FILEF &FILEK &TYPE &ACCP)

DCL &FILIB *CHAR 20
DCL &FILE *CHAR  10
DCL &LIB  *CHAR  10
DCL &MBR  *CHAR  10
DCL &PRG  *CHAR  10
DCL &OPT  *CHAR  10
DCL &ALL  *CHAR 1
DCL &RTN  *CHAR 1
DCL &RMV  *CHAR 1
DCL &TYPE *CHAR 1
DCL &QRY  *LGL
DCL &UPD  *CHAR 1
DCL &RST  *LGL
DCL &KEYL *CHAR 4
DCL &RCDL *CHAR 5
DCL &RCDLN *DEC (5 0)
DCL &RCDLI *INT
DCL &RCDS *DEC (10 0)
DCL &RCDSA *CHAR 10
DCL &ACCP *CHAR 1
DCL &OVR  *LGL  VALUE('0')
DCL &FILEF *CHAR  10
DCL &FILEK *CHAR  10
DCL &ID    *CHAR  7
DCL &MF    *CHAR  10
DCL &ML    *CHAR  10
DCL &SCNLV *CHAR  500
DCL &SCNLVL *CHAR  5
DCL &SCNKEY *CHAR  800
DCL &JOB   *CHAR  10
DCL &MSG   *CHAR  80
DCLF    DISPX

CHGVAR &PGMQ DIS
CHGVAR &SCNLVL '00000'

OVRDBF FFD QTEMP/&FILEF SECURE(*YES)
OVRDBF KF  QTEMP/&FILEK SECURE(*YES)


RTN:

CHGVAR &RCDL 0
RTVMBRD    FILE(&LIB/&FILE) NBRCURRCD(&RCDS)
CHGVAR &RCDSA &RCDS
 CALL    PGM(DSPFLDS) PARM(&ALL &RTN &KEYL &ACCP &QRY +
                       &RCDL &FILE &LIB &MBR &RCDLN &RCDSA &TYPE)

             MONMSG     MSGID(CPF5035 CPF5029 RNQ1299 RNX0000) EXEC(DO)
     RTVJOBA    JOB(&JOB)
     SNDBRKMSG  MSG('Cannot handle this file type. Possibly +
                   has NULL data field.') TOMSGQ(&job) +
                          MSGTYPE(*INQ) RPYMSGQ(&job)

  goto end
ENDDO



IF (&RTN *EQ '1') (GOTO END)

IF (&ACCP *EQ 'K') DO
 CHGJOB SWS(10XXXXXX)
/*  OVRDBF     FILE(INPUTK) TOFILE(&LIB/&FILE) MBR(&MBR) +
         SHARE(*YES) SEQONLY(*NO)  SECURE(*YES) */
IF (&QRY )   DO
 REMSG:
    /* query is disabled */
     GOTO BYQRY
 REQRY:      SNDRCVF    RCDFMT(SLT)
             IF (&IN01 *OR &IN02) GOTO BYQRY
             CHGVAR &OPT '*INP'
             IF (&UPD *EQ 'Y') (CHGVAR &OPT '*ALL')
   /*        OPNQRYF    FILE((INPUTK)) OPTION(&OPT) QRYSLT(&QSLT) +
                          KEYFLD(*FILE) SEQONLY(*NO) +
             MONMSG CPF9899 EXEC(DO)                 +
             RCVMSG     MSGTYPE(*ANY)                +
             SNDF       RCDFMT(SLTC)                 +
             GOTO REMSG                              +
                                ENDDO                */
                       ENDDO
              ENDDO
BYQRY:
IF (&ACCP *EQ 'A') DO
            CHGJOB SWS(01XXXXXX)
   /*      OVRDBF     FILE(INPUTR) TOFILE(&LIB/&FILE) MBR(&MBR) +
                          SHARE(*YES) SEQONLY(*NO) SECURE(*YES) */
     IF (&QRY )         DO
 REMSGA:

    /* query is disabled */
     GOTO BYQRYA
 REQRYA:     SNDRCVF    RCDFMT(SLT)
             IF (&IN01 *OR &IN02) GOTO BYQRYA
             CHGVAR &OPT '*INP'
             IF (&UPD = 'Y') (CHGVAR &OPT '*ALL')
  /*         OPNQRYF    FILE((INPUTR)) OPTION(&OPT) QRYSLT(&QSLT) +
                          KEYFLD(*FILE) SEQONLY(*NO)  +
             MONMSG CPF9899 EXEC(DO)                  +
                RCVMSG     MSGTYPE(*ANY)              +
                SNDF       RCDFMT(SLTC)               +
                GOTO REMSGA                           +
                CHGVAR     VAR(&IN20) VALUE('1')      +
    SDAMSG:     RCVMSG     RMV(*NO) MSG(&MSG)         +
                IF         COND(&MSG ¬= ' ') THEN(DO) +
                SNDPGMMSG  MSG(&MSG)                  +
                GOTO       SDAMSG                     +
                ENDDO                                 +
                SNDF       RCDFMT(SLTC)               +
                GOTO       REMSGA                     +
                                ENDDO                  */

                    ENDDO
            ENDDO
BYQRYA:

CHGVAR &RCDLN &RCDL
CHGVAR &RCDLI &RCDLN


 CALL  DISP_UPD (&ALL &RTN &KEYL &UPD &SCNLV  &SCNLVL &SCNKEY +
        &FILE &LIB &MBR &RCDLI &ACCP )


IF (&QRY )  (DO)
   IF (&ACCP *EQ 'K') DO
/*   CLOF     INPUTK */
/* MONMSG CPF0000    */
                   ENDDO
   IF (&ACCP *EQ 'A') DO
/* CLOF     INPUTR  */
/* MONMSG CPF0000   */
                   ENDDO
ENDDO

IF (&RTN *EQ '3') DO
  GOTO BYQRYA
  ENDDO

IF (&RTN *EQ '1') DO
  CHGVAR &RTN '0'
  GOTO RTN
  ENDDO



END:  ENDPGM

</pre>

## == DSPFF.CMD ===

<pre>
  /*   TO COMPILE */

  /*   CRTCMD CMD(*CURLIB/DSPFF) PGM(*LIBL/DSPFFCPP) SRCFILE(*LIBL/QCMDSRC) */
  /*          SRCMBR(DSPFF) VLDCKR(DSPFFCPV) */
             CMD        PROMPT('Display file in field format')

             PARM       KWD(FILE) TYPE(QUAL1) MIN(1) MAX(1) +
                          PROMPT('File')

             PARM       KWD(MBR) TYPE(*NAME) DFT(*FIRST) +
                          SPCVAL((*FILE) (*FIRST)) MIN(0) MAX(1) +
                          PROMPT('Member')

             PARM       KWD(UPD ) TYPE(*CHAR) LEN(1) DFT(N) +
                          RSTD(*YES) VALUES('Y' 'N' 'y' 'n') +
                          PROMPT('Update data (Y/N)')

             PARM       KWD(RST ) TYPE(*CHAR) LEN(1) DFT(N) +
                          RSTD(*YES) VALUES('Y' 'N' 'y' 'n') +
                          PROMPT('Get DDS again.')

             PARM       KWD(REL ) TYPE(*CHAR) LEN(1) DFT(N) +
                          RSTD(*YES) VALUES('Y' 'N' 'y' 'n') +
                          PROMPT('Show Relations')


 QUAL1:      QUAL       TYPE(*NAME) LEN(10)
             QUAL       TYPE(*NAME) LEN(10) DFT(*LIBL  ) +
                          SPCVAL(*LIBL  ) +
                          PROMPT('Library name')

</pre>

## == DSPFFCPP.CLLE ===

<pre>

/* Command processing program for DSPFF command */

PGM (&FILIB  &MBR &UPD &RST &REL)

DCL &FILIB *CHAR 20
DCL &FILE *CHAR  10
DCL &LIB  *CHAR  10
DCL &SFILE *CHAR  10
DCL &SLIB  *CHAR  10
DCL &MBR  *CHAR  10
DCL &OPT  *CHAR  10
DCL &ALL  *CHAR 1
DCL &RTN  *CHAR 1
DCL &RMBR  *CHAR  10

DCL &QRY  *LGL
DCL &UPD  *LGL
DCL &REL  *CHAR 1
DCL &RST  *CHAR 1

DCL &RCDL *CHAR 5
DCL &RCDLN *DEC (5 0)
DCL &ACCP *CHAR 1
DCL &OVR  *LGL  VALUE('0')
DCL &FILEF *CHAR  10
DCL &FILEK *CHAR  10
DCL &ID    *CHAR  7
DCL &MF    *CHAR  10
DCL &ML    *CHAR  10
DCL &TYPE  *CHAR  1
DCL &PHY   *CHAR  10
DCL &PHYLIB *CHAR  10

RMVLIBLE QTEMP
MONMSG CPF0000
ADDLIBLE QTEMP *FIRST
MONMSG CPF0000 EXEC(GOTO END)

RESET:
CHGVAR &FILE  &FILIB
CHGVAR &LIB   (%SST(&FILIB 11 10))
IF (&LIB *EQ ' ')     (CHGVAR &LIB '*LIBL')
IF (&MBR *EQ '*FILE') (CHGVAR &MBR &FILE)
IF (&MBR *EQ '*FIRST') (DO)
 RTVMBRD    FILE(&LIB/&FILE) RTNMBR(&RMBR)
 CHGVAR &MBR &RMBR
ENDDO
CHGVAR &FILEF ('FF'||(%SST(&FILE 1 8)))
CHGVAR &FILEK ('KF'||(%SST(&FILE 1 8)))

IF (&RST= 'Y') DO
DLTF   &FILEF
MONMSG CPF0000
DLTF   &FILEK
MONMSG CPF0000
ENDDO


CHKOBJ (QTEMP/&FILEF) *FILE
  MONMSG CPF9801 EXEC(DO)
  DSPFFD  FILE(&LIB/&FILE) OUTPUT(*OUTFILE) OUTFILE(QTEMP/&FILEF)
  DSPFD (&LIB/&FILE) TYPE(*ACCPTH) OUTPUT(*OUTFILE) OUTFILE(QTEMP/&FILEK)
  CHGVAR &RTN '2'
ENDDO

CHGPF QTEMP/&FILEF LVLCHK(*NO)
CHGPF QTEMP/&FILEK LVLCHK(*NO)

 CALL DSPCHKF (&FILEK &TYPE &PHY &PHYLIB &ACCP)
IF (&REL = 'Y' ) DO
  IF (&TYPE *EQ 'P') DO
    CHGVAR &PHY &FILE
    CHGVAR &PHYLIB &LIB
   ENDDO
CALL  DSPFFR (&PHY &PHYLIB &SFILE &SLIB)
 IF (&SFILE *NE ' ') DO
  IF ((&SFILE *NE &FILE) *OR (&SLIB *NE &LIB)) DO
   CHGVAR &FILIB (&SFILE||&SLIB)
   CHGVAR &REL '0'
   RTVMBRD    FILE(&SLIB/&SFILE) RTNMBR(&RMBR)
   CHGVAR &MBR &RMBR
  IF (&MBR  *EQ &FILE) THEN(CHGVAR &MBR '*FILE     ')
  GOTO  RESET
  ENDDO
 ENDDO
ENDDO

CALL  DSPDVR (&FILIB  &MBR &UPD &RST &RTN &FILE &LIB &FILEF &FILEK &TYPE &ACCP)

RCLRSC

END:
CLOF  OPNID(&FILE)
MONMSG CPF0000



ENDPGM

</pre>

## == DSPFFCPV.CLLE ===

<pre>
/* VALIDITY CHECKER FOR DSPFL COMMAND */


PGM (&FILIB   &MBR &UPD &RST &REL)

DCL &FILIB  *CHAR 20
DCL &FILE *CHAR  10
DCL &LIB  *CHAR  10
DCL &MBR  *CHAR  10
DCL &UPD  *CHAR  1
DCL &RST  *CHAR  1
DCL &REL  *CHAR  1
DCL &OBJATR *CHAR 10
DCL &AUT    *CHAR  8

DCL &MSGDTA *CHAR 40
DCL &ERROR  *LGL

CHGVAR &FILE  &FILIB
CHGVAR &LIB   (%SST(&FILIB 11 10))
IF (&MBR *EQ '*FILE') (CHGVAR &MBR  &FILE  )

CHGVAR &AUT '*READ   '
IF ((&UPD *EQ 'Y') *OR (&UPD *EQ 'y')) (CHGVAR &AUT '*CHANGE')

CHKOBJ   (&LIB/&FILE) OBJTYPE(*FILE) MBR(*NONE)  +
  AUT( &AUT   )
  MONMSG (CPF9899 CPF9801 CPF9802  CPF9820 CPF9830) EXEC(DO)
/*  CHGVAR (&MSGDTA) VALUE('    '||&FILE||&LIB)                   */
/*  SNDPGMMSG MSGID(USR0006) MSGF(*LIBL/QUSERMSG) MSGTYPE(*DIAG) +*/
/*            MSGDTA(&MSGDTA)                                     */
    SNDPGMMSG  MSG('Not authorised to the file.') +
                          MSGTYPE(*DIAG)
    CHGVAR (&ERROR) '1'
  ENDDO
  MONMSG (CPF9810) EXEC(DO)
    CHGVAR (&MSGDTA) VALUE('    '||&LIB)
/*  SNDPGMMSG MSGID(USR0008) MSGF(*LIBL/QUSERMSG) MSGTYPE(*DIAG)  +*/
/*            MSGDTA(&MSGDTA)                                      */
    SNDPGMMSG  MSG('Not authorised to the file.') +
                          MSGTYPE(*DIAG)
    CHGVAR (&ERROR) '1'
  ENDDO


IF (*NOT &ERROR) DO

RTVOBJD    OBJ(&LIB/&FILE) OBJTYPE(*FILE) OBJATR(&OBJATR)
CHGVAR &AUT '*READ   '
IF ((&UPD *EQ 'Y') *OR (&UPD *EQ 'y')) (CHGVAR &AUT '*CHANGE')

CHKOBJ     OBJ(&LIB/&FILE) OBJTYPE(*FILE) MBR(&MBR) +
                          AUT(&AUT)

  MONMSG (CPF9815 )  EXEC(DO)
/*  CHGVAR (&MSGDTA) VALUE('    '||&MBR||&FILE||&LIB)              */
/*  SNDPGMMSG MSGID(USR0007) MSGF(*LIBL/QUSERMSG) MSGTYPE(*DIAG) + */
/*            MSGDTA(&MSGDTA)                                      */
             SNDPGMMSG  MSG('Not authorised to the file.') +
                          MSGTYPE(*DIAG)
    CHGVAR (&ERROR) '1'
  ENDDO
  MONMSG (CPF0000 )  EXEC(DO)
/*  SNDPGMMSG MSGID(USR0022) MSGF(*LIBL/QUSERMSG) MSGTYPE(*DIAG) + */
/*            MSGDTA(&MSGDTA)                                      */
             SNDPGMMSG  MSG('Not authorised to the file.') +
                          MSGTYPE(*DIAG)
    CHGVAR (&ERROR) '1'
  ENDDO
ENDDO

IF (&ERROR)   (SNDPGMMSG MSGID(CPF0002) MSGF(QCPFMSG) MSGTYPE(*ESCAPE))



ENDPGM

</pre>

## == DSPFFR.CLLE ===

<pre>

/* CALL BY DXS TO SHOW FILE RELATIONS / ACCESS PATHS */

PGM  (&PHY &PHYLIB &SFILE &SLIB)

/* DISPLAY ACCESS PATHS */

DCL &PHY    *CHAR  10
DCL &PHYLIB *CHAR  10
DCL &SFILE  *CHAR  10
DCL &SLIB   *CHAR  10


DCLF QTEMP/DBR

/* CREATE WORK FILES */
CALL  DSPCRTWRK

DLTF QTEMP/DBR
MONMSG CPF0000

 DSPDBR     FILE(&PHYLIB/&PHY) OUTPUT(*OUTFILE) +
   OUTFILE(QTEMP/DBR) OUTMBR(*FIRST *REPLACE)
 CHGPF QTEMP/DBR LVLCHK(*NO)

NEXT: RCVF
 MONMSG CPF0000 EXEC(GOTO END)
 IF (&WHREFI *NE ' ') DO
 DSPFD      FILE(&WHRELI/&WHREFI) TYPE(*ACCPTH) +
         OUTPUT(*OUTFILE) OUTFILE(QTEMP/REL) OUTMBR(*FIRST *ADD)
 CHGPF QTEMP/REL LVLCHK(*NO)
 DSPFD      FILE(&WHRELI/&WHREFI) TYPE(*SELECT) +
         OUTPUT(*OUTFILE) OUTFILE(QTEMP/SEL) OUTMBR(*FIRST *ADD)
 CHGPF QTEMP/SEL LVLCHK(*NO)
         ENDDO
GOTO NEXT

END:
 DSPFD      FILE(&PHYLIB/&PHY   ) TYPE(*ACCPTH) +
         OUTPUT(*OUTFILE) OUTFILE(QTEMP/REL) OUTMBR(*FIRST *ADD)
 CHGPF QTEMP/REL LVLCHK(*NO)

CHGVAR &SFILE '          '
CHGVAR &SLIB  '          '

OVRDBF SEL QTEMP/SEL
OVRDBF REL QTEMP/REL
CALL  DSPFFRR (&SFILE &SLIB)
DLTOVR *ALL

ENDPGM

</pre>

## == DSPFFRR.RPGLE ===

<pre>
     H OPTIMIZE(*NONE) OPTION(*NODEBUGIO)
     H DFTACTGRP(*NO) ACTGRP(*CALLER)

      *    FILE RELATIONS DISPLAYER
      * REQUIRES FILES TO COMPILE
      *

     FREL       IF   E             DISK
     FSEL       IF   E             DISK
     FDSPFFRRF  CF   E             WORKSTN
     F                                     SFILE(S01:RS01)
     F                                     SFILE(S02:RS02)
     F                                     INFDS(SFINF)
      *

      *
     DDSPFFRR          PR
     D                               10
     D                               10
     DDSPFFRR          PI
     D  SFILE                        10
     D  SLIB                         10

      //  SCREEN LEVELS
     D @SCN            S              6    DIM(50)
     D @NSCN           S              6
     D @LV             S              5  0
     D @ERR            S                   LIKE(@TRUE)
     D @FILE           S             10A   INZ('DISPY  ')
     D WRKSWS          S              1
     D I               S              4B 0


     D @TRUE           S              1A   INZ('1')
     D @FALSE          S              1A   INZ('0')
     D @OK             S                   LIKE(@TRUE)
     D @LOOP           S                   LIKE(@TRUE)

      //
     D RS01            S              4S 0
     D RS02            S              4S 0
      //
      // PARMS FOR SFL LOOPING
     D SFC01           S                   LIKE(RS01)
     D SFC02           S                   LIKE(RS01)

      // Program Status
     D                SDS
     D  PGM                    1     10
     D  WSID                 244    253
     D  USER                 254    263
      //
      //
     D SFINF           DS
     D  RRRN                 376    377B 0
     D  SRN                  378    379B 0

      //  MESSAGE DATA
     D @DTA1           DS            80
     D @DTA2           DS           500
      //
     D MAIN            PR

     D @S01BLD         PR
     D @S01PRC         PR
     D @S01PRS         PR
     D @S02BLD         PR
     D @S02PRC         PR
     D
     D @R9999          PR

     D @OPADJ          PR             2A
     D  OPT                           2A


      /FREE
            *INLR = *ON;
            MAIN();


       //--------------*INZSR-------------------------------//
           BEGSR   *INZSR;

        //  Set the TOP level (Exit if user backs up to here)
              @LV = 1;
              @SCN(@LV)  = '*END  ';
        //  Set the Initial Screen to display
              @LV = @LV + 1;
              @SCN(@LV) = 'S01BLD ';

            ENDSR;
      /END-FREE
       //###################################################//

        //*************************************************************
     P    MAIN         B

     D MAIN            PI

     D I               S              4B 0

      /FREE
          EXSR      @INZSR;
       //
       // THIS IS THE CONTROLLING LOOP TO DRIVE THE NEXT PANEL TO DISPLAY
          DOW       @LOOP = @LOOP;
       // GET THE SCREEN NAME FROM THE SCREEN STACK ARRAY
            @NSCN  = @SCN(@LV);
          SELECT;
         //  SELECT FIELDS FOR DISPLAY

         // SFL TO SELECT THE FILE FIELDS
           WHEN      @NSCN = 'S01BLD';
                             @S01BLD();
           WHEN      @NSCN = 'S01PRC';
                             @S01PRC();
           WHEN      @NSCN = 'S01PRS';
                             @S01PRS();
           WHEN      @NSCN = 'S02BLD';
                             @S02BLD();
           WHEN      @NSCN = 'S02PRC';
                             @S02PRC();
          OTHER;
            //  CATCH ALL (NEVER USED)
              @R9999();
              LEAVE;
          ENDSL;

        //  CF3 EXIT
          IF  *IN03 = *ON;
            LEAVE;
          ENDIF;

       //   CF12 PREVIOUS
          IF  *IN12 = *ON;
               *IN12 = *OFF;
               @LV   = @LV -1;
               @NSCN = @SCN(@LV);
          ENDIF;

       //  Backed out to last level, Exit
          IF     @NSCN = '*END';
                   LEAVE;
          ENDIF;

         ENDDO;

         RETURN;

       //--------------*INZSR-------------------------------//
           BEGSR   @INZSR;
              @NSCN = *BLANK;

          ENDSR;
       //-ENDSR---*INZSR-------------------------------//
      /END-FREE

     P    MAIN         E


       //###################################################//
       //###################################################//
       //###################################################//
      /space 3
     P @S01BLD         B

     D @S01BLD         PI

     D WFILE           S                   LIKE(APFILE )
     D WLIB            S                   LIKE(APLIB  )

          //  Build/Rebuild the subfile

      /FREE
           EXSR      @INZSR;

           EXSR      BLD;

         //  SFL IS BUILT, PROCESS THE SFL CONTROL
           @LV = @LV + 1;
           @SCN(@LV) = 'S01PRC ' ;
            RETURN ;

       //--------------  BLD -------------------------------//
           BEGSR     BLD;

            EXSR      CLR;


          SETLL 1    QWHFDACP;

          DOW @LOOP = @LOOP;
          READ      QWHFDACP;
          IF %EOF;
           LEAVE;
          ENDIF;


          EXSR MOV;
          //
           RS01   = RS01 + 1;
          WRITE S01;
         ENDDO;


         // Position to TOP of subfile
            SRS01 = 1;
            SFC01 = RS01;
           ENDSR;

       //--------------  CLR -------------------------------//
           BEGSR   CLR;

               *IN51 = *OFF;
               *IN52 = *OFF;
               *IN53 = *ON;
               WRITE     C01;
               *IN53 = *OFF;
               RS01  = 0   ;
               SFC01 = 0   ;
               S01FUNC = *BLANK;
               ENDSR;

       //--------------  MOV -------------------------------//
           BEGSR   MOV;

            C01APBOF =  APBOF ;
            C01APBOL =  APBOL ;

           IF APBOF = *BLANK AND APBOL =  *BLANK;
           C01APBOF = APFILE;
           C01APBOL = APLIB;
           ENDIF;

         //  Load the subfile record

          IF APFILE = WFILE  AND
             APLIB  = WLIB ;
             *IN56 = *ON ;
                  S01APFILE  =   *BLANK;
                  S01APLIB   =   *BLANK;
                  S01APACCP  =   *BLANK;
                  S01APUNIQ  =   *BLANK;
                  S01APSELO  =   *BLANK;
                  S01APFTYP  =   *BLANK;
                  S01APJOIN  =   *BLANK;
                  S01APKEYO  =   *BLANK;
                  S01APKSEQ  =   APKSEQ ;
                  S01APKSIN  =   APKSIN ;
                  S01APKEYF  =   APKEYF ;
            ELSE       ;
             WFILE = APFILE;
             WLIB  = APLIB ;
             *IN56 = *OFF;
                  S01APFILE  =   APFILE ;
                  S01APLIB   =   APLIB  ;
                  S01APACCP  =   APACCP ;
                  S01APUNIQ  =   APUNIQ ;
                  S01APSELO  =   APSELO ;
                  S01APFTYP  =   APFTYP ;
                  S01APJOIN  =   APJOIN ;
                  S01APKEYO  =   APKEYO ;
                  S01APKSEQ  =   APKSEQ ;
                  S01APKSIN  =   APKSIN ;
                  S01APKEYF  =   APKEYF ;
          ENDIF;

           ENDSR;

       //--------------*INZSR-------------------------------//
           BEGSR     @INZSR;
               @NSCN = *BLANK;
           ENDSR;
      /END-FREE

     P @S01BLD         E

       //###################################################//
       //###################################################//

      /space 3
     P @S01PRC         B

     D @S01PRC         PI

          //
          //
     D WRKRC           S              4S 0

      /FREE
           EXSR      @INZSR;

            WRITE     R01;
       //
            DOW       @LOOP = @LOOP;

           //
           // Write SFL Control
             IF        SFC01 > 0;
                *IN51 = *ON;
             ENDIF;
               *IN52 = *ON;


               EXFMT     C01;
           //  Setoff errors
                 *IN89 = *OFF;
           //
           //  Exit and Previous Screen
             IF        *IN03 = *ON;
                LEAVE;
             ENDIF;
             IF        *IN12 = *ON;
                 LEAVE;
             ENDIF;


         //  Process the subfile
               @LV = @LV + 1;
               @SCN(@LV) = 'S01PRS';
               LEAVE;

            ENDDO;
       //
            RETURN;

      /space 3


       //--------------*INZSR-------------------------------//
           BEGSR     @INZSR;
               @NSCN = *BLANK;
           ENDSR;
      /END-FREE
     P @S01PRC         E

       //###################################################//
       //###################################################//
       //###################################################//
      /space 3
     P @S01PRS         B

     D @S01PRS         PI

          //
          //
     D WRKRC           S              4S 0

      /FREE

          EXSR      @INZSR;

         //  Process the subfile
           EXSR      SFL;
           RETURN;

       //--------------  SFL -------------------------------//
           BEGSR      SFL;
        //  Process the subfile

           FOR       WRKRC = 1 TO SFC01 + 1 ;
               CHAIN  WRKRC   S01;
                 IF        NOT %FOUND;
         //  Finished with the subfile
                    @LV = @LV -1;
                    LEAVE;
                 ENDIF;

         //   GET SELECTED FILE
            IF   @OPADJ(S01FUNC) =   ' X';
               SFILE  = S01APFILE;
               SLIB   = S01APLIB ;
               *IN03 = '1';
                LEAVE;
            ENDIF;


         //   SHOW SELECT RULES
            IF   @OPADJ(S01FUNC) =   ' R';
              @LV = @LV + 1;
              @SCN(@LV) = 'S02BLD ';
                 S01FUNC =  '  ';
                 UPDATE    S01;
              LEAVE;
            ENDIF;

           ENDFOR;

           ENDSR;
       //---------------------------------------------------//



       //--------------*INZSR-------------------------------//
           BEGSR     @INZSR;
               @NSCN = *BLANK;
           ENDSR;


      /END-FREE
     P @S01PRS         E


      /space 3
     P @S02BLD         B

     D @S02BLD         PI

          //  Build/Rebuild the subfile
      /FREE

          EXSR @INZSR;

          C02APFILE  =  S01APFILE ;
          C02APLIB   =  S01APLIB  ;

         EXSR BLD;

         //  SFL IS BUILT, PROCESS THE CONTROL
           @LV = @LV + 1;
           @SCN(@LV) = 'S02PRC ';
       RETURN;
       //--------------  BLD -------------------------------//
       BEGSR   BLD;

         EXSR CLR;


          SETLL 1    QWHFDSO ;

          DOW @LOOP = @LOOP;

          READ      QWHFDSO ;
          IF %EOF;
           LEAVE;
          ENDIF;

          If SOFILE = S01APFILE  AND
             SOLIB  = S01APLIB ;
          EXSR MOV;

          //
           RS02   = RS02 + 1;
          WRITE S02;
          ENDIF;
         ENDDO;

         // Position to TOP of subfile
         SRS02 = 1;
         SFC02 = RS02;
         ENDSR;

       //--------------  CLR -------------------------------//
         BEGSR  CLR;
          *IN51 = *OFF;
          *IN52 = *OFF;
          *IN53 = *ON;
          WRITE C02;
          *IN53 = *OFF;
           RS02 =0;
           SFC02=0;

         ENDSR;

       //--------------  MOV -------------------------------//
        BEGSR  MOV;
         //  Load the subfile record

          S02SOFLD  = SOFLD  ;
          S02SORULE = SORULE ;
          S02SOCOMP = SOCOMP ;
          S02SOVALU = SOVALU ;



         ENDSR;

       //--------------*INZSR-------------------------------//
         BEGSR  @INZSR;
           @NSCN = *BLANK;
         ENDSR;

      /END-FREE
     P @S02BLD         E

       //###################################################//
       //###################################################//
       //###################################################//
      /space 3
     P @S02PRC         B

     D @S02PRC         PI

          //
          //
     D WRKRC           S              4S 0

      /FREE

          EXSR @INZSR;

         WRITE R02;

       //
       DOW @LOOP = @LOOP;

           //
           // Write SFL Control
           IF SFC02 > 0;
             *IN51 = *ON;
           ENDIF;
           *IN52 = *ON;
           EXFMT C02;
           //
           //  Setoff errors
           *IN89 = *OFF;
           //
           //  Exit and Previous Screen

           @LV = @LV -2;
             LEAVE;


         //  Process the subfile

       ENDDO;
       //
       RETURN;

      /space 3
       //--------------*INZSR-------------------------------//
         BEGSR  @INZSR;

           @NSCN = *BLANK;
         ENDSR;
      /END-FREE
     P @S02PRC         E


       //###################################################//
       //###################################################//
       //###################################################//

     P @R9999          B
        //  Invalid Panel
     D @R9999          PI

     P @R9999          E


      /space 3
       //###################################################//
       //###################################################//
       //###################################################//
     P @OPADJ          B
        //   RIGHT ADJ OPTION , zero suppress

     D @OPADJ          PI             2A
     D  OPT                           2A

      /FREE
         EVALR  OPT   = %trimr(OPT);
         If %SubSt(OPT:1:1) =  '0';
         OPT   = ' ' +  %SubSt(OPT:2:1);
         EndIf;
         RETURN OPT;
      /END-FREE
     P @OPADJ          E

       //###################################################//
       //###################################################//

</pre>

## == DSPFFRRF.DSPF ===

<pre>

     A*%%TS  SD  20101208  163705  KOLMANNF    REL-V5R4M0  5722-WDS
     A*
      * REQUIRES FILES TO COMPILE
      *   CRTDUPOBJ  OBJ(QAFDSELO) FROMLIB(QSYS)
      *              OBJTYPE(*FILE) TOLIB(QTEMP) NEWOBJ(SEL)
      *   CRTDUPOBJ  OBJ(QAFDACCP) FROMLIB(QSYS)
      *         OBJTYPE(*FILE) TOLIB(QTEMP) NEWOBJ(ACC)


     A*%%EC
     A                                      DSPSIZ(24 80 *DS3)
     A                                      PRINT
     A                                      CF03(03)
     A                                      CF12(12)
     A          R S01                       SFL
     A*%%TS  SD  20101208  163705  KOLMANNF    REL-V5R4M0  5722-WDS
     A            S01FUNC        2A  I  4  3
     A  55
     AO 56                                  DSPATR(PR)
     A            S01APFILE R        O  4  6REFFLD(QWHFDACP/APFILE QTEMP/REL)
     A            S01APLIB  R        O  4 17REFFLD(QWHFDACP/APLIB QTEMP/REL)
     A            S01APACCP R        O  4 29REFFLD(QWHFDACP/APACCP QTEMP/REL)
     A            S01APUNIQ R        O  4 33REFFLD(QWHFDACP/APUNIQ QTEMP/REL)
     A            S01APSELO R        O  4 37REFFLD(QWHFDACP/APSELO QTEMP/REL)
     A            S01APFTYP R        O  4 41REFFLD(QWHFDACP/APFTYP QTEMP/REL)
     A            S01APJOIN R        O  4 45REFFLD(QWHFDACP/APJOIN QTEMP/REL)
     A            S01APKEYO R        O  4 48REFFLD(QWHFDACP/APKEYO QTEMP/REL)
     A            S01APKSEQ R        O  4 53REFFLD(QWHFDACP/APKSEQ QTEMP/REL)
     A            S01APKSIN R        O  4 57REFFLD(QWHFDACP/APKSIN QTEMP/REL)
     A            S01APKEYF R        O  4 61REFFLD(QWHFDACP/APKEYF QTEMP/REL)
     A          R C01                       SFLCTL(S01)
     A*%%TS  SD  20101208  163705  KOLMANNF    REL-V5R4M0  5722-WDS
     A                                      SFLSIZ(0019)
     A                                      SFLPAG(0018)
     A                                      OVERLAY
     A  50                                  SFLEND
     A  51                                  SFLDSP
     A  52                                  SFLDSPCTL
     A  53                                  SFLCLR
     A            SRS01          4S 0H      SFLRCDNBR(CURSOR)
     A*
     A                                  1 18'FILE RELATIONS for '
     A            C01APBOF  R        O  1 39REFFLD(QWHFDACP/APBOF QTEMP/REL)
     A                                  1 51'Lib.'
     A            C01APBOL  R        O  1 56REFFLD(QWHFDACP/APBOL QTEMP/REL)
     A                                  2 32'Uni SEL         LIFO ASC Key'
     A                                  3  6'File       Library    Acc Key OMT -
     A                                      TYP  J  FIFO DSC Sgn Key'
     A          R R01
     A                                 24  3'F3-Exit'
     A                                 22  3'R - Display Select/Omit rules'
     A                                 23  3'X - Select for display'
      *
     A          R R02
     A                                 24  3'F3-Exit'
     A          R S02                       SFL
     A                                      SFLNXTCHG
     A            S02SOFLD  R        O  4  4REFFLD(QWHFDSO/SOFLD QTEMP/SEL)
     A            S02SORULE R        O  4 17REFFLD(QWHFDSO/SORULE QTEMP/SEL)
     A            S02SOCOMP R        O  4 22REFFLD(QWHFDSO/SOCOMP QTEMP/SEL)
     A            S02SOVALU R        O  4 28REFFLD(QWHFDSO/SOVALU QTEMP/SEL)

     A          R C02                       SFLCTL(S02 )
     A                                      OVERLAY
     A  50                                  SFLEND
     A  51                                  SFLDSP
     A  52                                  SFLDSPCTL
     A  53                                  SFLCLR
     A                                      SFLSIZ(0019)
     A                                      SFLPAG(0018)
     A            SRS02          4S 0H      SFLRCDNBR(CURSOR)
     A*
     A                                  1  6'FILE SELECTS   for '
     A            C02APFILE R        O  2  7REFFLD(QWHFDSO/SOFILE QTEMP/SEL)
     A                                  2 20'Lib.'
     A            C02APLIB  R        O  2 25REFFLD(QWHFDSO/SOLIB QTEMP/SEL)
     A                                  3  4'Field'
     A                                  3 28'Select/Omit Value'
     A                                  3 16'S/O'
     A                                  3 21'COMP'

</pre>

## == DSPFLDS.RPGLE ===

<pre>
     H OPTIMIZE(*NONE) OPTION(*NODEBUGIO)
     H DFTACTGRP(*NO) ACTGRP(*CALLER) ALWNULL(*USRCTL)

      //***************************************************************
      //
      //  PROGRAM ID : DSPFLDS
      //  Description: DISPLAY A FILES FIELDS FOR SELECTION

      //    needs files KF  FFD to compile use following commands
      // DSPFD (&LIB/&FILE) TYPE(*ACCPTH) OUTPUT(*OUTFILE) OUTFILE(QTEMP/KF)
      // DSPFFD  FILE(&LIB/&FILE) OUTPUT(*OUTFILE) OUTFILE(QTEMP/FFD)
      //***************************************************************
      // MODIFICATIONS:
      // MOD   SR   DATE    MODIFICATION SUMMARY
      //
      //***************************************************************
      //
     FKF        IF   E             DISK
     FFFD       UF   E             DISK
     F* INPUT     IF   F32766  2000AIDISK    KEYLOC(1)
     F*                                    INFDS(INFDS)
     FDSPFLDSF  CF   E             WORKSTN
     F                                     SFILE(S01:RS01)
     F                                     INFDS(SFINF)
      //
      //

      //  SCREEN LEVELS
     D @SCN            S              6    DIM(50)
     D @NSCN           S              6
     D @LV             S              5  0
     D @ERR            S                   LIKE(@TRUE)
     D @FILE           S             10A   INZ('DSPFLDS  ')
     D WRKSWS          S              1
     D I               S              4B 0


     D @TRUE           S              1A   INZ('1')
     D @FALSE          S              1A   INZ('0')
     D @OK             S                   LIKE(@TRUE)
     D @LOOP           S                   LIKE(@TRUE)

      //
     D RS01            S              4S 0
      //
      // PARMS FOR SFL LOOPING
     D SFC01           S                   LIKE(RS01)

      // Program Status
     D                SDS
     D  PGM                    1     10
     D  WSID                 244    253
     D  USER                 254    263
      //
      //
     D SFINF           DS
     D  RRRN                 376    377B 0
     D  SRN                  378    379B 0

      //
     D FLD             S             10    DIM(9000)
     D KEY             S             10    DIM(99)
      *
     D*INFDS           DS
     D* FILE                  83     92
     D* LIB                   93    102
     D* MBR                  129    138
     D* RCDL                 125    126B 0
     D* RCDS                 156    159B 0
     D* ACCTP                160    160

     D                 DS
     D  WHCOLD                 1     60
     D  WHCHD1                 1     20
     D  WHCHD2                21     40
     D  WHCHD3                41     60

     D                 DS
     D  POSN                   1     10
     D  P1                     1     10    DIM(10)

     D  POSNN                 11     20
     D  P2                    11     20    DIM(10)


      *
      //  MESSAGE DATA
     D @DTA1           DS            80
     D @DTA2           DS           500
      //
     D MAIN            PR

     D @S01BLD         PR
     D @S01PRC         PR
     D @S01PRS         PR
     D
     D @R9999          PR

     D @OPADJ          PR             2A
     D  OPT                           2A

      *
     DDSPFLDS          PR
     D                                1
     D                                1
     D                                4
     D                                1
     D                                1
     D                                5
     D                               10
     D                               10
     D                               10
     D                                5S 0
     D                               10A
     D                                1
     DDSPFLDS          PI
     D  ALL                           1
     D  RTN                           1
     D  KEYLNG                        4
     D  ACCP                          1
     D  QRY                           1
     D  RCDLN                         5
     D  FILE                         10
     D  LIB                          10
     D  MBR                          10
     D  RCDL                          5S 0
     D  RCDS                         10A
     D  ACCTP                         1
      *
     D KEYLN           S              4S 0
     D RCDLEN          S              5S 0
     D NUM7            S              7P 0
      *-------------------------------------------------------------------
      * QMHRTVM API (Retrieve Message text)
      *-------------------------------------------------------------------
     D  RtvMsgTxt      PR          1024
     D   RMsgId                       7    Const
     D   RMsgFle                     10    Const
     D   RMsgLib                     10    Const
     D   RMsgLvl                      1    Const

     D GETROWCOL       PR
     D                               10A   const
     D                               10A   const
     D                               10A   const
     D                               32A   const
     D                                3P 0
     D                                3P 0

     D SysDate         PR             8S 0
     D SysTime         PR             6S 0
     D DayOfWeek       PR            10I 0
     D                                 D   value datfmt(*iso)
       // Message file names
     D  cMsgLib        C                   Const('*LIBL     ')
     D  cMsgF1         C                   Const('MSGF1     ')
     D  cMsgF2         C                   Const('MSGF2     ')
     D  cMsgLvl1       C                   Const('1')
     D  cMsgLvl2       C                   Const('2')

      *
     I*INPUT     NS  01
     I*                                  1  256  D

      /FREE
            *INLR = *ON;
            MAIN();


       //--------------*INZSR-------------------------------//
           BEGSR   *INZSR;

        //  Set the TOP level (Exit if user backs up to here)
              @LV = 1;
              @SCN(@LV)  = '*END  ';
        //  Set the Initial Screen to display
              @LV = @LV + 1;
              @SCN(@LV) = 'S01BLD ';

       //    DUMMY I/O TO GET NUMBER OF RECORDS IN FILE
       //    READ      INPUT;
       //   SFL IS NOT LOADED
       //   READ THE LIST OF KEY FIELDS IN THE FILE SO THAT WE CAN LATER MARK TH


               I     =   0;

               DOW  @LOOP = @LOOP;
                READ      QWHFDACP;
                IF  %EOF;
                 LEAVE;
                ENDIF;
                 I = I + 1;
                 KEY(I) = APKEYF;
               ENDDO;
            ENDSR;
      /END-FREE
       //###################################################//

        //*************************************************************
     P    MAIN         B

     D MAIN            PI

     D I               S              4B 0

      /FREE
          EXSR      @INZSR;
       //
       // THIS IS THE CONTROLLING LOOP TO DRIVE THE NEXT PANEL TO DISPLAY
          DOW       @LOOP = @LOOP;
       // GET THE SCREEN NAME FROM THE SCREEN STACK ARRAY
            @NSCN  = @SCN(@LV);
          SELECT;
         //  SELECT FIELDS FOR DISPLAY

         // SFL TO SELECT THE FILE FIELDS
           WHEN      @NSCN = 'S01BLD';
              @S01BLD();
           WHEN      @NSCN = 'S01PRC';
              @S01PRC();
           WHEN      @NSCN = 'S01PRS';
              @S01PRS();
          OTHER;
            //  CATCH ALL (NEVER USED)
              @R9999();
              LEAVE;
          ENDSL;

        //  CF3 EXIT
          IF  *IN03 = *ON;
            LEAVE;
          ENDIF;

       //   CF12 PREVIOUS
          IF  *IN12 = *ON;
               *IN12 = *OFF;
               @LV   = @LV -1;
               @NSCN    = @SCN(@LV);
          ENDIF;

       //  Backed out to last level, Exit
          IF     @NSCN = '*END';
                   LEAVE;
          ENDIF;

         ENDDO;

         KEYLNG  = %EDITC(KEYLN:'X');
         RETURN;

       //--------------*INZSR-------------------------------//
           BEGSR   @INZSR;
              @NSCN = *BLANK;


       // CLEAR FIELD SELECTIONS
              IF  RTN  =  '2';
                SETLL 1    QWHDRFFD;
               DOW  @LOOP = @LOOP;
                READ      QWHDRFFD ;
                IF  %EOF;
                 LEAVE;
                ENDIF;
                   WHFIOB = ' ';
                   UPDATE    QWHDRFFD;
               ENDDO;

       // SET FILE I/O TO FIRST RCD IN FILE
                SETLL 1    QWHDRFFD;
                   RTN = '0';
              ELSE;
                CHAIN  1  QWHDRFFD;
                SETLL  1  QWHDRFFD;
              ENDIF;
          ENDSR;
       //-ENDSR---*INZSR-------------------------------//
      /END-FREE

     P    MAIN         E


       //###################################################//
       //###################################################//
       //###################################################//
      /space 3
     P @S01BLD         B

     D @S01BLD         PI

     D  SZ             DS             6
     D  LEN1                   1      1
     D  LEN2                   2      3
     D  LEN3                   1      3
     D  COMA                   4      4
     D  DEC1                   5      5
     D  DEC2                   5      6

     D                 DS
     D K                       1      3  0
     D KA                      2      3

          //  Build/Rebuild the subfile

      /FREE
           EXSR      @INZSR;

           EXSR      BLD;

              RCDLEN = RCDL;
              RCDLN = %CHAR(RCDLEN);

         //  SFL IS BUILT, PROCESS THE SFL CONTROL
           @LV = @LV + 1;
           @SCN(@LV) = 'S01PRC ' ;
            RETURN ;
       //--------------  BLD -------------------------------//
           BEGSR     BLD;

            EXSR      CLR;


           DOW       @LOOP = @LOOP;

             READ      QWHDRFFD;
                IF  %EOF;
                 LEAVE;
                ENDIF;
            EXSR      MOV;

       // FLAG THE KEY FIELDS
                  K = %LOOKUP(WHFLDE :KEY);
                     WHDFTL  = K ;
                     UPDATE    QWHDRFFD;

            RS01   = RS01 + 1;
            WRITE     S01;
           ENDDO;

         // Position to TOP of subfile
            SRS01 = 1;
            SFC01 = RS01;
           ENDSR;

       //--------------  CLR -------------------------------//
           BEGSR   CLR;
               RCDL = 0;
               I     =  0;
               CLEAR FLD;
               KEYLN = 0;

               *IN51 = *OFF;
               *IN52 = *OFF;
               *IN53 = *ON;
               WRITE     C01;
               *IN53 = *OFF;
               RS01  = 0   ;
               SFC01 = 0   ;
               S01OPT= *BLANK;
               ENDSR;

       //--------------  MOV -------------------------------//
           BEGSR   MOV;
         //  Load the subfile record


             S01OPT   =  WHFIOB ;
             S01WHFLDB  = WHFLDB;
             S01WHFLDT  = WHFLDT;
             S01WHFLD =  WHFLDE ;
             S01SFLD  =  WHFLDE ;
             S01FROM = WHFOBO;
             S01TO   = WHFLDB + WHFOBO -1 ;

             RCDL = RCDL + WHFLDB;

       //  KEY FIELDS
             S01KEYFLD   = '  ';
               K = %LOOKUP(WHFLDE :KEY);
                  IF K <> 0;
                     S01KEYFLD = KA;
                   IF   K <  10;
                    %SUBST(S01KEYFLD:1:1) = 'K';
                   ENDIF;
                     KEYLN = KEYLN +  WHFLDB;
                  ENDIF;
        //  FORMAT THE FIELD LENGTH
                  S01SIZE  =  '      ';
                  SZ       =  '      ';
                  IF WHFLDD =       0;
                      LEN3   = %SUBST(%EDITC(WHFLDB:'Z'):3:3);
                   ELSE;
                      LEN2   = %EDITC(WHFLDD:'Z') ;
                      COMA = ',';

                      IF     WHFLDP >  9;
                        DEC2 = %CHAR(WHFLDP);
                      ELSE;
                        DEC1 = %CHAR(WHFLDP);
                      ENDIF;
                  ENDIF;
                  IF   LEN1 =  '0';
                       LEN1 = ' ';
                  ENDIF;
                  S01SIZE = SZ;

                   S01DESC = WHFTXT;
                   IF    S01DESC=   ' ';
                      S01DESC  =  WHCOLD ;
                   ENDIF;

                   I = I + 1;
                   FLD(I) =  S01WHFLD;

           ENDSR;

       //--------------*INZSR-------------------------------//
           BEGSR     @INZSR;
               @NSCN = *BLANK;
           ENDSR;
      /END-FREE

     P @S01BLD         E

       //###################################################//
       //###################################################//

      /space 3
     P @S01PRC         B

     D @S01PRC         PI

          //
          //
     D WRKRC           S              4S 0
     D C01CHK          S                   LIKE(C01POSN)

      /FREE
           EXSR      @INZSR;

            WRITE     R01;

       //
            DOW       @LOOP = @LOOP;

           //
           // Write SFL Control
             IF        SFC01 > 0;
                *IN51 = *ON;
             ENDIF;
               *IN52 = *ON;
               EXFMT     C01;
           //  Setoff errors
                 *IN89 = *OFF;
           //
           //  Exit and Previous Screen
             IF        *IN03 = *ON;
               RTN = '1';
                LEAVE;
             ENDIF;

             IF        *IN12 = *ON;
                @LV = @LV -1;
                 LEAVE;
             ENDIF;

           //  Set up for qry selection and exit
             IF        *IN06 = *ON;
               *IN03 = *ON;
               QRY = '1';
               LEAVE;
             ENDIF;

         //  POSITION
             IF   C01POSN <> ' ';
               EXSR POS;
               ITER;
             ENDIF;

         //  Process the subfile
               @LV = @LV + 1;
               @SCN(@LV) = 'S01PRS';
               LEAVE;

            ENDDO;
       //
            RETURN;

      /space 3

       //--------------POS   -------------------------------//
           BEGSR     POS;


           FOR       WRKRC = 1 TO SFC01;
               CHAIN  WRKRC   S01;
                 IF        NOT %FOUND;
                    LEAVE;
                 ENDIF;

                 C01CHK  = %SUBST(S01WHFLD :1 : %LEN(%TRIM(C01POSN)));
                 IF   (C01POSN  = C01CHK  );
                    SRS01  = WRKRC;
                    LEAVE;
                 ENDIF;

           ENDFOR;


           ENDSR;


       //--------------*INZSR-------------------------------//
           BEGSR     @INZSR;
               @NSCN = *BLANK;

            C01FILE    =  FILE;
            C01LIB     =  LIB;
            C01MBR     =  MBR;

            RCDLEN = RCDL;
            RCDLN = %CHAR(RCDLEN);
            C01RCDL    =  RCDL ;
            C01ACCTP   =  ACCP;
            C01WHTEXT  =  WHTEXT;
            NUM7       =  %dec(RCDS:7:0);
            C01RCORDS  =  NUM7;
            C01POSN    =  '  ' ;
            C01WHNAME  =  WHNAME;

           ENDSR;
      /END-FREE

     P @S01PRC         E

       //###################################################//
       //###################################################//
       //###################################################//
      /space 3
     P @S01PRS         B

     D @S01PRS         PI

          //
          //
     D WRKRC           S              4S 0
     D FX              S              5S 0

      /FREE

          EXSR      @INZSR;

         //  Process the subfile
           EXSR      SFL;
           *IN03 = '1';
           RETURN;

       //--------------  SFL -------------------------------//
           BEGSR      SFL;
        //  Process the subfile

           FOR       WRKRC = 1 TO SFC01+1;
               CHAIN  WRKRC   S01;
                 IF        NOT %FOUND;
         //  Finished with the subfile
         //  RETURN TO REBUILD LEVEL
                    @LV = @LV -2;
                    LEAVE;
                 ENDIF;

         //     RIGHT ADJUST OPTION
               S01OPT  = @OPADJ(S01OPT);

         //    UPDATE SELECTIONS
               EXSR UPD;

           ENDFOR;

           ENDSR;
       //---------------------------------------------------//

       //--------------UPD ---------------------------------//
           BEGSR      UPD;

       // UPDATE FIELD NAMES AND SELECT FLAG
                 FX = %LOOKUP(S01SFLD :FLD);
                 CHAIN  FX  QWHDRFFD;
                 WHFLDE  =  S01WHFLD;

                 IF @OPADJ(S01OPT) = ' S' OR
                    @OPADJ(S01OPT) = ' O';
                     ALL    = %TRIM(S01OPT);
                     WHFIOB = %TRIM(S01OPT);
                 ENDIF;

                 IF @OPADJ(S01OPT) = ' ';
                     WHFIOB = ' ';
                 ENDIF;
                  UPDATE  QWHDRFFD;

           ENDSR;


       //--------------*INZSR-------------------------------//
           BEGSR     @INZSR;
               ALL   = '1';
               @NSCN = *BLANK;
           ENDSR;


      /END-FREE
     P @S01PRS         E

       //###################################################//
       //###################################################//
       //###################################################//

     P @R9999          B
        //  Invalid Panel
     D @R9999          PI

     P @R9999          E


      /space 3
       //###################################################//
       //###################################################//
       //###################################################//
     P @OPADJ          B
        //   RIGHT ADJ OPTION , zero suppress

     D @OPADJ          PI             2A
     D  OPT                           2A

      /FREE
         EVALR  OPT   = %trimr(OPT);
         If %SubSt(OPT:1:1) =  '0';
         OPT   = ' ' +  %SubSt(OPT:2:1);
         EndIf;
         RETURN OPT;
      /END-FREE
     P @OPADJ          E

       //###################################################//
       //###################################################//
       //###################################################//
     P  RtvMsgTxt      B
      //************************************************************************
      // API Call: QMHRTVM Retrieve Message text
      //************************************************************************


       // USAGE
       // MsgTxt = RtvMsgTxt('MSG0001':cMsgF3:cMsgLib:cMsgLvl1);

     D  RtvMsgTxt      PI          1024
     D   RMsgId                       7    Const
     D   RMsgFle                     10    Const
     D   RMsgLib                     10    Const
     D   RMsgLvl                      1    Const

      // Retrieve Message Description API Prototype
     D  Get_Message    PR                  ExtPgm('QMHRTVM')
     D                             4000    Options(*VarSize)
     D                               10I 0 Const
     D                                8    Const
     D                                7
     D                               20    Const
     D                            32765    Options(*VarSize)
     D                               10I 0 Const
     D                               10    Const
     D                               10    Const
     D                             8192    Options(*VarSize)
     D                               10
     D                                9B 0
     D                                9B 0

      // Define Variables for QMHRTVM API call:
      // --------------------------------------
      // Return variables
     D  MessageInfo    DS          4000
     D   Data                  1   4000
     D   OSMSG                65     68B 0
     D   LMsgR                69     72B 0
     D   LMsgA                73     76B 0
     D   OSMSGH               77     80B 0
     D   LMsgHR               81     84B 0
     D   LMsgHA               85     88B 0

      // Required input variables
     D   MessageLen    S             10I 0
     D   MessageForm   S              8
     D   MessageIden   S              7
     D   MessageFile   S             20
     D   Replacement   S          32765
     D   ReplaceLen    S             10I 0
     D   ReplaceSub    S             10
     D   ReturnCtl     S             10

     D   RetrieveOpt   S             10
     D   ConvToCCSID   S              9B 0
     D   ReplDtaCCSID  S              9B 0

     D   Return_Text   S           1024

     D  ErrorCode      DS                  Qualified
     D   BytesProv                    4B 0 Inz(0)
     D   BytesAvail                   8B 0 Inz(0)
     D   ExceptionId                  7
     D   Reserved                     1
     D   ExceptionDta               512
      /FREE

         // Load API parameter fields
         MessageInfo   = *blanks;
         MessageLen    = 4000;
         MessageForm   = 'RTVM0300';
         MessageIden   = RMsgId;
         MessageFile   = RMsgFle + RMsgLib;
         Replacement   = *blanks;
         ReplaceLen    = %Len(Replacement);
         ReplaceSub    = '*YES';
         ReturnCtl     = '*YES';
         RetrieveOpt   = '*MSGID';
         ConvToCCSID   = 0;
         ReplDtaCCSID  = 0;

         // Retrieve message description
         Get_Message(MessageInfo :
                     MessageLen  :
                     MessageForm :
                     MessageIden :
                     MessageFile :
                     Replacement :
                     ReplaceLen  :
                     ReplaceSub  :
                     ReturnCtl   :
                     ErrorCode   :
                     RetrieveOpt :
                     ConvToCCSID :
                     ReplDtaCCSID);

         // Process Return variables
         Return_Text = *blanks;

         // If no errors, determine the correct portion of the message text
         If ErrorCode.BytesProv = 0;
           Select;
           When RMsgLvl = '1';
               Return_Text = %Subst(data:OSMSG+1:LMsgA);   // Msg Lvl 1
           When RMsgLvl = '2';
               Return_Text = %Subst(data:OSMSGH+1:LMsgHA);   // Msg Lvl 2
           EndSl;
         Else;
           Return_Text = 'Get_Message failed.';
         EndIf;

         // Return to calling point
         Return Return_Text;

      /END-FREE
     P                 E


       //###################################################//
       //###################################################//
       //###################################################//
     P GETROWCOL       B
      *
      *    Retreive a DSPF FIELD  Row and Col
      *    Used for Setting  CSRLOC for cursor positioning
      *    USAGE
      *    GETROWCOL  (FILE :'*LIBL' : FORMAT : FLDNAM : ROW : COL)
      *
     D GETROWCOL       PR
     D   schFile                     10A   const
     D   schLib                      10A   const
     D   schFormat                   10A   const
     D   schString                   32A   const
     D   rtnROW                       3P 0
     D   RtnCOL                       3P 0

     D GETROWCOL       PI
     D   schFile                     10A   const
     D   schLib                      10A   const
     D   schFormat                   10A   const
     D   schString                   32A   const
     D   rtnROW                       3P 0
     D   RtnCOL                       3P 0

     D QUSCRTUS        PR                  ExtPgm('QUSCRTUS')
     D   UserSpace                   20A   CONST
     D   ExtAttrib                   10A   CONST
     D   InitialSize                 10I 0 CONST
     D   InitialVal                   1A   CONST
     D   PublicAuth                  10A   CONST
     D   Text                        50A   CONST
     D   Replace                     10A   CONST options(*nopass)
     D   ErrorCode                32767A   options(*varsize:*nopass)

     D QUSPTRUS        PR                  ExtPgm('QUSPTRUS')
     D   UserSpace                   20A   CONST
     D   Pointer                       *

     D QUSDLTUS        PR                  ExtPgm('QUSDLTUS')
     D   UserSpace                   20A   CONST
     D   ErrorCode                32767A   options(*varsize)

     D QUSLFLD         PR                  ExtPgm('QUSLFLD')
     D   UsrSpc                      20A   const
     D   Format                       8A   const
     D   QualFile                    20A   const
     D   RcdFmt                      10A   const
     D   UseOvrd                      1A   const
     D   ErrorCode                32767A   options(*nopass:*varsize)

     D ErrorCode       ds                  qualified
     D   BytesProv                   10I 0 inz(0)
     D   BytesAvail                  10I 0 inz(0)

     D ListHeader      ds                  based(p_ListHeader)
     d   ListOffset                  10I 0 overlay(ListHeader:125)
     d   EntryCount                  10I 0 overlay(ListHeader:133)
     d   EntrySize                   10I 0 overlay(ListHeader:137)

     D Field           ds                  based(p_Field)
     D                                     qualified
     D  Name                         10a
     D  FILLER                      438a
     d  DspRow                       10i 0
     d  DspCol                       10i 0

     D TEMPSPC         C                   'GETROWCOL QTEMP'

     D x               s             10I 0

      /free

                  rtnrow =    999;
                  rtnrow =    999;
           // --------------------------------------------------
           // Delete the user space if it exists (ignore errors)
           ErrorCode.BytesProv = %size(ErrorCode);
           QUSDLTUS( TEMPSPC: ErrorCode );
           ErrorCode.BytesProv = 0;

           // --------------------------------------------------
           // Create a new 128k user space
           QUSCRTUS( TEMPSPC : 'SCHTEXT' : 128 * 1024   : x'00'
                   : '*EXCLUDE' : 'List of fields in file' : '*NO'
                   : ErrorCode );

           // --------------------------------------------------
           // Dump list of fields in file to user space
           // Invaid data is ignored an 999 returned for row and col
           monitor;
           QUSLFLD( TEMPSPC : 'FLDL0100'  : SchFile + SchLib
                  : SchFormat  : *OFF  : ErrorCode );
               on-Error;
                 RETURN;
            EndMon;
           // --------------------------------------------------
           // Get a pointer to the user space
           QUSPTRUS( TEMPSPC: p_ListHeader );

           // --------------------------------------------------
           // Loop through all fields in space, to get the field we need
           for x = 0 to (EntryCount - 1);
               p_Field = p_ListHeader + ListOffset + (EntrySize * x);

               if Field.Name = schString;
                  rtnRow =    Field.DspRow;
                  rtnCol =    Field.DspCol;
                 leave;
               endif;
           endfor;

           // --------------------------------------------------
           // Delete temp user space & end
           QUSDLTUS( TEMPSPC: ErrorCode );

            return;

      /end-free
     P                 E

</pre>


## == DSPFLDSF.DSPF ===

<pre>

     A*%%TS  SD  20101203  131649  KOLMANNF    REL-V5R4M0  5722-WDS
     A*  90/01/08  12:52:36                REL-R01M02  5728-PW1
     A*            16:33:07                REL-R08M00  5714-UT1
     A*%%EC
     A                                      DSPSIZ(24 80 *DS3)
     A                                      REF(*LIBL/QADSPFFD)
     A                                      PRINT
     A                                      CA03(03 'End of job')
     A                                      CA12(12 'Previous')
     A                                      CA04(04 'Add FIELDS')
     A                                      CA05(05 'Attr changes')
     A                                      CF06(06 'Field Select')
     A                                      CA07(07 'Name changes')
     A*****
     A*            15:04:39                REL-R08M00  5714-UT1
     A          R S01                       SFL
     A*%%TS  SD  20101203  131649  KOLMANNF    REL-V5R4M0  5722-WDS
     A  40                                  SFLNXTCHG
     A            S01OPT         2A  B  7  2
     A            S01KEYFLD      2A  O  7  5DSPATR(HI)
     A            S01WHFLD  R        B  7  8REFFLD(WHFLDI)
     A  23                                  DSPATR(HI)
     A N23                                  DSPATR(PR)
     A            S01WHFLDB R        B  7 19REFFLD(WHFLDB)
     A                                      EDTCDE(Z)
     A  25                                  DSPATR(HI)
     A N25                                  DSPATR(PR)
     A            S01SIZE        6A  O  7 25
     A            S01FROM        4Y 0O  7 32EDTCDE(Z)
     A            S01TO          4Y 0O  7 37EDTCDE(Z)
     A            S01DESC       35A  O  7 44
     A            S01WHFLDT R        B  7 42REFFLD(WHFLDT)
     A  25                                  DSPATR(HI)
     A N25                                  DSPATR(PR)
     A            S01SFLD   R        H      REFFLD(WHFLDI)
     A*****
     A*
     A          R C01                       SFLCTL(S01)
     A*%%TS  SD  20101203  131649  KOLMANNF    REL-V5R4M0  5722-WDS
     A                                      SFLSIZ(0015)
     A                                      SFLPAG(0014)
     A  88                                  CSRLOC(ROW01      COL01)
     A                                      OVERLAY
     A                                      TEXT('WORK WITH FIELDS')
     A  51                                  SFLDSP
     A  52                                  SFLDSPCTL
     A  53                                  SFLCLR
     A  99                                  SFLEND
     A            SRS01          4S 0H      SFLRCDNBR(CURSOR)
     A*
     A  89        C01MSG        79   M
     A            ROW01          3S 0H
     A            COL01          3S 0H
     A                                  1  3'File'
     A            C01FILE       10A  O  1  8DSPATR(HI)
     A                                  1 20'Lib'
     A            C01LIB        10A  O  1 24DSPATR(HI)
     A                                  1 37'Mbr'
     A            C01MBR        10A  O  1 41DSPATR(HI)
     A                                  1 53'Rcdlen'
     A            C01RCDL        4S 0O  1 60DSPATR(HI)
     A                                  1 66'Access'
     A            C01ACCTP       1A  O  1 73DSPATR(HI)
     A                                  2  3'Text'
     A            C01WHTEXT R        O  2  9REFFLD(WHTEXT)
     A                                      DSPATR(HI)
     A                                  2 60'#Records'
     A            C01RCORDS      7Y 0O  2 69DSPATR(HI)
     A                                      EDTCDE(Z)
     A            C01POSN       10A  I  3  7
     A                                  4  2'Select/Omit (S/O) fields for displ-
     A                                      ay.(Default *ALL)'
     A                                  5 11'Use Select Or Omit,not Select with-
     A                                       Omit'
     A                                  6  8'Name       Bytes  Size  From  To T-
     A                                      p   Description'
     A                                  4 54'Format'
     A            C01WHNAME R        O  4 61REFFLD(QWHDRFFD/WHNAME)
     A                                      DSPATR(HI)
     A          R R01
     A                                 23  2'F3-Exit F6-Data Sel'

</pre>

## == DSPQRYF.DSPF ===

<pre>
     A                                      DSPSIZ(24 80 *DS3)
     A                                      PRINT
     A                                      CF02(02 'return')
     A                                      CF03(01 'exit')
     A          R SLT
     A                                      OVERLAY
     A                                  1  2'Qryslt:'
     A            QSLT        1509A  B  1 12CHECK(LC)
     A                                 20  1'F2-Return '
     A          R SLTR                      SFL
     A                                      SFLMSGRCD(21)
     A            MSGKEY                    SFLMSGKEY
     A            PGMQ                      SFLPGMQ
     A          R SLTC                      SFLCTL(SLTR   )
     A                                      OVERLAY
     A                                      SFLSIZ(50) SFLPAG(3)
     A N20                                  SFLEND
     A N20                                  SFLDSP
     A N20                                  SFLDSPCTL
     A N20                                  SFLINZ
     A  20                                  SFLCLR
     A            PGMQ                      SFLPGMQ

</pre>

## == DSPUDDS.DSPF ===

<pre>
     A                                      DSPSIZ(24 80 *DS3)
     A                                      PRINT
     A                                      OPENPRT
     A                                      HELP
     A                                      INDARA
     A          R PUT                       USRDFN
     A          R GET                       USRDFN
     A                                      INVITE

</pre>

## == ERRNO_H.RPGLE ===

<pre>
     /*-
      * Copyright (c) 2001 Scott C. Klement
      * All rights reserved.
      *
      * Redistribution and use in source and binary forms, with or without
      * modification, are permitted provided that the following conditions
      * are met:
      * 1. Redistributions of source code must retain the above copyright
      *    notice, this list of conditions and the following disclaimer.
      * 2. Redistributions in binary form must reproduce the above copyright
      *    notice, this list of conditions and the following disclaimer in the
      *    documentation and/or other materials provided with the distribution.
      *
      * THIS SOFTWARE IS PROVIDED BY THE AUTHOR AND CONTRIBUTORS ``AS IS'' AND
      * ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
      * IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPO
      * ARE DISCLAIMED.  IN NO EVENT SHALL THE AUTHOR OR CONTRIBUTORS BE LIABLE
      * FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTI
      * DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS
      * OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION)
      * HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRI
      * LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WA
      * OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF
      * SUCH DAMAGE.
      *
      */


      ** ERRNO_H --  Header file for working with C-Runtime and
      **     UNIX-Type API error handling routines.
      **                                               SCK 04/25/01
      **
      **  To use this:
      **       1)  put a /COPY ERRNO_H in the D-specs of your program.
      **       2)  put a "/define ERRNO_LOAD_PROCEDURE", followed by a
      **               2nd "/COPY ERRNO_H" somewhere that procedures
      **               are allowed to be defined :)
      **       3)  bind to the QC2LE binding directory.
      **
      **
      /if not defined(ERRNO_LOAD_PROCEDURE)

      *-------------------------------------------------------------------
      * error constant definitions
      *-------------------------------------------------------------------

      * these values come originally from file QCLE/H member ERRNO

      * domain error in math function
     D EDOM            C                   3001
      * range error in math function
     D ERANGE          C                   3002
      * truncation on I/O operation
     D ETRUNC          C                   3003
      * file has not been opened
     D ENOTOPEN        C                   3004
      * file not opened for read
     D ENOTREAD        C                   3005
      * file opened for record I/O
     D ERECIO          C                   3008
      * file not opened for write
     D ENOTWRITE       C                   3009
      * stdin cannot be opened
     D ESTDIN          C                   3010
      * stdout cannot be opened
     D ESTDOUT         C                   3011
      * stderr cannot be opened
     D ESTDERR         C                   3012
      * bad offset to seek to
     D EBADSEEK        C                   3013
      * invalid file name specified
     D EBADNAME        C                   3014
      * invalid file mode specified
     D EBADMODE        C                   3015
      * invalid position specifier
     D EBADPOS         C                   3017
      * no record at specified position
     D ENOPOS          C                   3018
      * no ftell if more than 1 member
     D ENUMMBRS        C                   3019
      * no ftell if too many records
     D ENUMRECS        C                   3020
      * invalid function pointer
     D EBADFUNC        C                   3022
      * record not found
     D ENOREC          C                   3026
      * message data invalid
     D EBADDATA        C                   3028
      * bad option on I/O function
     D EBADOPT         C                   3040
      * file not opened for update
     D ENOTUPD         C                   3041
      * file not opened for delete
     D ENOTDLT         C                   3042
      * padding occurred on write operation
     D EPAD            C                   3043
      * bad key length option
     D EBADKEYLN       C                   3044
      * illegal write after read
     D EPUTANDGET      C                   3080
      * illegal read after write
     D EGETANDPUT      C                   3081
      * I/O exception non-recoverable error
     D EIOERROR        C                   3101
      * I/O exception recoverable error
     D EIORECERR       C                   3102

      * The following were taken from QSYSINC/SYS ERRNO:

      *  Permission denied.
     D EACCES          C                   3401
      *  Not a directory.
     D ENOTDIR         C                   3403
      *  No space available.
     D ENOSPC          C                   3404
      *  Improper link.
     D EXDEV           C                   3405
      *  Operation would have caused the process
     D EWOULDBLOCK     C                   3406
      *  Operation would have caused the process
     D EAGAIN          C                   3406
      *  Interrupted function call.
     D EINTR           C                   3407
      *  The address used for an argument was no
     D EFAULT          C                   3408
      *  Operation timed out
     D ETIME           C                   3409
      *  No such device or address
     D ENXIO           C                   3415
      *  Socket closed
     D ECLOSED         C                   3417
      *  Address already in use.
     D EADDRINUSE      C                   3420
      *  Address not available.
     D EADDRNOTAVAIL   C                   3421
      *  The type of socket is not supported in
     D EAFNOSUPPORT    C                   3422
      *  Operation already in progress.
     D EALREADY        C                   3423
      *  Connection ended abnormally.
     D ECONNABORTED    C                   3424
      *  A remote host refused an attempted conn
     D ECONNREFUSED    C                   3425
      *  A connection with a remote socket was r
     D ECONNRESET      C                   3426
      *  Operation requires destination address.
     D EDESTADDRREQ    C                   3427
      *  A remote host is not available.
     D EHOSTDOWN       C                   3428
      *  A route to the remote host is not avail
     D EHOSTUNREACH    C                   3429
      *  Operation in progress.
     D EINPROGRESS     C                   3430
      *  A connection has already been establish
     D EISCONN         C                   3431
      *  Message size out of range.
     D EMSGSIZE        C                   3432
      *  The network is not currently available.
     D ENETDOWN        C                   3433
      *  A socket is connected to a host that is
     D ENETRESET       C                   3434
      *  Cannot reach the destination network.
     D ENETUNREACH     C                   3435
      *  There is not enough buffer space for th
     D ENOBUFS         C                   3436
      *  The protocol does not support the speci
     D ENOPROTOOPT     C                   3437
      *  Requested operation requires a connecti
     D ENOTCONN        C                   3438
      *  The specified descriptor does not refer
     D ENOTSOCK        C                   3439
      *  Operation not supported.
     D ENOTSUP         C                   3440
      *  Operation not supported.
     D EOPNOTSUPP      C                   3440
      *  The socket protocol family is not suppo
     D EPFNOSUPPORT    C                   3441
      *  No protocol of the specified type and d
     D EPROTONO...
     DSUPPORT          C                   3442
      *  The socket type or protocols are not co
     D EPROTOTYPE      C                   3443
      *  An error indication was sent by the pee
     D ERCVDERR        C                   3444
      *  Cannot send data after a shutdown.
     D ESHUTDOWN       C                   3445
      *  The specified socket type is not suppor
     D ESOCKTNO...
     D SUPPORT         C                   3446
      *  A remote host did not respond within th
     D ETIMEDOUT       C                   3447
      *  The protocol required to support the sp
     D EUNATCH         C                   3448
      *  Descriptor not valid.
     D EBADF           C                   3450
      *  Too many open files for this process.
     D EMFILE          C                   3452
      *  Too many open files in the system.
     D ENFILE          C                   3453
      *  Broken pipe.
     D EPIPE           C                   3455
      *  File exists.
     D EEXIST          C                   3457
      *  Resource deadlock avoided.
     D EDEADLK         C                   3459
      *  Storage allocation request failed.
     D ENOMEM          C                   3460
      *  The synchronization object no longer ex
     D EOWNERTERM      C                   3462
      * The synchronization object was destroyed
     D EDESTROYED      C                   3463
      *  Operation terminated.
     D ETERM           C                   3464
      *  Maximum link count for a file was excee
     D EMLINK          C                   3468
      *  Seek request not supported for object.
     D ESPIPE          C                   3469
      *  Function not implemented.
     D ENOSYS          C                   3470
      *  Specified target is a directory.
     D EISDIR          C                   3471
      *  Read-only file system.
     D EROFS           C                   3472
      *  Unknown system state.
     D EUNKNOWN        C                   3474
      *  Iterator is invalid.
     D EITERBAD        C                   3475
      *  A damaged object was encountered.
     D EDAMAGE         C                   3484
      *  A loop exists in the symbolic links.
     D ELOOP           C                   3485
      *  A path name is too long.
     D ENAMETOOLONG    C                   3486
      *  No locks available
     D ENOLCK          C                   3487
      *  Directory not empty.
     D ENOTEMPTY       C                   3488
      *  System resources not available to compl
     D ENOSYSRSC       C                   3489
      *  Conversion error.
     D ECONVERT        C                   3490
      *  Argument list too long.
     D E2BIG           C                   3491
      *  Conversion stopped due to input charact
     D EILSEQ          C                   3492
      * Object has soft damage.
     D ESOFTDAMAGE     C                   3497
      *  User not enrolled in system distributio
     D ENOTENROLL      C                   3498
      *  Object is suspended.
     D EOFFLINE        C                   3499
      * Object is a read only object.
     D EROOBJ          C                   3500
      * Area being read from or written to is lo
     D ELOCKED         C                   3506
      * Object too large.
     D EFBIG           C                   3507
      * The semaphore, shared memory, or message
     D EIDRM           C                   3509
      * The queue does not contain a message of
     D ENOMSG          C                   3510
      * File ID conversion of a directory failed
     D EFILECVT        C                   3511
      * A File ID could not be assigned when lin
     D EBADFID         C                   3512
      * A File ID could not be assigned when lin
     D ESTALE          C                   3513
      * No such process.
     D ESRCH           C                   3515
      * Process not enabled for signals.
     D ENOTSIGINIT     C                   3516
      * No child process.
     D ECHILD          C                   3517
      * The operation would have exceeded the ma
     D ETOOMANYREFS    C                   3523
      * Function not allowed.
     D ENOTSAFE        C                   3524
      * Object is too large to process.
     D EOVERFLOW       C                   3525
      * Journal damaged.
     D EJRNDAMAGE      C                   3526
      * Journal inactive.
     D EJRNINACTIVE    C                   3527
      * Journal space or system storage error.
     D EJRNRCVSPC      C                   3528
      * Journal is remote.
     D EJRNRMT         C                   3529
      * New journal receiver is needed.
     D ENEWJRNRCV      C                   3530
      * New journal is needed.
     D ENEWJRN         C                   3531
      * Object already journaled.
     D EJOURNALED      C                   3532
      * Entry too large to send.
     D EJRNENTTOOLONG  C                   3533
      * Object is a Datalink object.
     D EDATALINK       C                   3534

      * The following values are defined by POSIX ISO/IEC 9945-1:1990
      *  (these were also taken from QCLE/H member ERRNO)

      * invalid argument
     D EINVAL          C                   3021
      * input/output error
     D EIO             C                   3006
      * no such device
     D ENODEV          C                   3007
      * resource busy
     D EBUSY           C                   3029
      * no such file or library
     D ENOENT          C                   3025
      * operation not permitted
     D EPERM           C                   3027

      *-------------------------------------------------------------------
      * prototype definitions
      *-------------------------------------------------------------------
     D @__errno        PR              *   ExtProc('__errno')

     D strerror        PR              *   ExtProc('strerror')
     D    errnum                     10I 0 value

     D perror          PR                  ExtProc('perror')
     D    comment                      *   value options(*string)

      /if not defined(SOCKUTIL_H)
     D errno           PR            10I 0
      /endif
      /endif

      *-------------------------------------------------------------------
      * procedure definitions:
      *-------------------------------------------------------------------
      /if not defined(SOCKUTIL_H)
      /if defined(ERRNO_LOAD_PROCEDURE)
     P errno           B
     D errno           PI            10I 0
     D p_errno         S               *
     D wwreturn        S             10I 0 based(p_errno)
     C                   eval      p_errno = @__errno
     c                   return    wwreturn
     P                 E
      /endif
      /endif

      /define ERRNO_H

</pre>

## == FFDL01.LF ===

<pre>
     A          R QWHDRFFD                  PFILE(FFD)
                K WHFILE

</pre>


## == NUMTOBIN.CLLE ===

<pre>
/* NUMERIC TO BINARY CONVERTER  */


PGM (&NUM  &BIN2  &BIN4 &BINTYP  )

DCL  VAR(&NUM) TYPE(*DEC) LEN(15 0)
DCL VAR(&BINTYP) TYPE(*CHAR) LEN(1)
DCL VAR(&BIN2) TYPE(*CHAR) LEN(2)
DCL VAR(&BIN4) TYPE(*CHAR) LEN(4)

IF (&BINTYP = '4') (CHGVAR %BIN(&BIN4) &NUM)
IF (&BINTYP = '2') (CHGVAR %BIN(&BIN2) &NUM)
ENDPGM

</pre>

## == RECIO_H.RPGLE ===

<pre>
      *-
      * Copyright (c) 2001-2010 Scott C. Klement
      * All rights reserved.
      *
      * Redistribution and use in source and binary forms, with or without
      * modification, are permitted provided that the following conditions
      * are met:
      * 1. Redistributions of source code must retain the above copyright
      *    notice, this list of conditions and the following disclaimer.
      * 2. Redistributions in binary form must reproduce the above copyright
      *    notice, this list of conditions and the following disclaimer in the
      *    documentation and/or other materials provided with the distribution.
      *
      * THIS SOFTWARE IS PROVIDED BY THE AUTHOR AND CONTRIBUTORS ''AS IS'' AND
      * ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
      * IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPO
      * ARE DISCLAIMED.  IN NO EVENT SHALL THE AUTHOR OR CONTRIBUTORS BE LIABLE
      * FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTI
      * DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS
      * OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION)
      * HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRI
      * LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WA
      * OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF
      * SUCH DAMAGE.
      *
      */

      *
      *  This header file contains the constants, data structures
      *  and prototypes used by the record i/o functions that are
      *  part of the C runtime libraries.
      *

      **-------------------------------------------------------
      *  Constants:
      **-------------------------------------------------------
     D EOF             C                   -1
     D FILENM_MAX      C                   39
     D ROPEN_MAX       C                   32767
     D RRN_EQ          C                   134218496
     D KEY_EQ          C                   184549632
     D KEY_GT          C                   218104064
     D KEY_LT          C                   150995200
     D KEY_LE          C                   167772416
     D KEY_GE          C                   201326848
     D KEY_NEXTUN      C                   83886336
     D KEY_PREVUN      C                   100663552
     D KEY_NEXTEQ      C                   234881280
     D KEY_PREVEQ      C                   251658496

     D FIRST           C                   16777984
     D LAST            C                   33555200
     D NEXT            C                   50332416
     D PREVIOUS        C                   67109632

     D START_FRC       C                   50331652
     D START           C                   16777220
     D END_FRC         C                   67108868
     D END             C                   33554436

     D DFT             C                   184549632
     D NO_LOCK         C                   1
     D NO_POSITN       C                   1048576
     D PRIOR           C                   4096
     D DATA_ONLY       C                   2
     D NULL_KEY_M      C                   8

     D READ_NEXT       C                   3
     D READ_PREV       C                   4

     D NOT_NULL_V      C                   '0'
     D NULL_VALUE      C                   '1'
     D MAPPING_ER      C                   '2'

     D DK_YES          C                   1
     D DK_NO           C                   0

      **-------------------------------------------------------
      *  "Record" file handle data type
      *     TODO: should probably define the structure,
      *        (but its not necessary to call the API)
      **-------------------------------------------------------
     D RFILE           S               *

      **-------------------------------------------------------
      *  I/O Feedback Structure  (returned by most Rreadx calls)
      *
      *  typedef struct {
      *    unsigned char               *key;
      *    _Sys_Struct_T               *sysparm;
      *    unsigned long                rrn;
      *    long                         num_bytes;
      *    short                        blk_count;
      *    char                         blk_filled_by;
      *    int                          dup_key   : 1;
      *    int                          icf_locate: 1;
      *    int                          reserved1 : 6;
      *    char                         reserved2[20];
      *  } _RIOFB_T;
      **-------------------------------------------------------
     D p_RIOFB_t       S               *
     D RIOFB_T         DS                  based(p_RIOFB_t)
     D  RI_key                         *
     D  RI_sysparm                     *
     D  RI_rrn                       10U 0
     D  RI_nbytes                    10I 0
     D  RI_blkcnt                     5I 0
     D  RI_blkfilb                    1A
     D  RI_flags                      1A
     D  RI_reserv                    20A

      *-------------------------------------------------------
      * Open Feedback Information:
      *
      *   typedef _Packed struct _XXDEV_LST_T {
      *      char        pgm_dev_name[10];                 10
      *      char        reserved1[50];                    60
      *      char        dev_desc_name[10];                70
      *      char        dev_class;                        71
      *      char        dev_type;                         72
      *      short       num_rows;                         76
      *      short       num_columns;                      80
      *
      *      /* BIT FLAGS...               */
      *
      *      int         blink_capability_flag    : 1;
      *      int         dev_location_flag        : 1;
      *      int         acquire_status_flag      : 1;
      *      int         invite_status_flag       : 1;
      *      int         data_avail_status_flag   : 1;
      *      int         transaction_status_flag  : 1;
      *      int         requester_dev_flag       : 1;
      *      int         DBCS_dev_flag            : 1;    81
      *      int                                  : 2;    /* reserved   */
      *      int         DBCS_keyboard_flag       : 1;
      *      int                                  : 5;    82
      *
      *      char        synch_level;                     83
      *      char        conversation_type;               84
      *      char        reserved2[50];                  134
      *   } _XXDEV_LST_T;                            (134 bytes long)
      *
      *   typedef _Packed struct _XXOPFB_T {
      *       char        odp_type[2];
      *       char        file_name[10];
      *       char        library_name[10];
      *       char        spool_file_name[10];
      *       char        spool_lib_name[10];
      *       short       spool_file_num;
      *       short       pgm_record_len;
      *       char        reserved1[2];
      *       char        member_name[10];
      *       char        reserved2[8];
      *       short       file_type;
      *       char        reserved3[3];
      *       short       rows;
      *       short       columns;
      *       int         num_records;
      *       char        access_type[2];
      *       char        dup_key_indic;
      *       char        src_file_indic;
      *       char        reserved4[10];
      *       char        reserved5[10];
      *       short       vol_label_offset;
      *       short       max_blocked_recs;
      *       short       overflow_line_num;
      *       short       blocked_rec_incr;
      *       char        reserved6[4];
      *
      *       /* MISCELLANEOUS FLAGS...     */
      *
      *       int                                  : 1;    /* reserved   */
      *       int         file_sharable_flag       : 1;
      *       int         commit_control_flag      : 1;
      *       int         commit_lock_level_flag   : 1;
      *       int         mbr_type_flag            : 1;
      *       int         field_level_file_flag    : 1;
      *       int         DBCS_capable_flag        : 1;
      *       int         EOF_delay_flag           : 1;
      *
      *       char        requester_dev_name[10];
      *       short       file_open_count;
      *       char        reserved7[2];
      *       short       num_based_pf_mbrs;
      *
      *       int         mult_mbr_process_flag    : 1;
      *       int         join_logical_file_flag   : 1;
      *       int         local_remote_data_flag   : 1;
      *       int         remote_AS400_S38_flag    : 1;
      *       int         sep_indic_area_flag      : 1;
      *       int         user_buffers_flag        : 1;
      *       int                                  : 2;      /* reserved   */
      *       char        reserved8[2];
      *       short       max_rcd_length;
      *       unsigned short  ccsid;
      *       int         null_capable             : 1;
      *       int         varlen_fields_file       : 1;
      *       int         varlen_record_file       : 1;
      *       int         ccsid_sub_char           : 1;
      *       int         reserved9                : 4;
      *       char        reserved10[4];
      *       short       max_pgm_devices;
      *       short       num_pgm_devices;
      *       _XXDEV_LST_T dev_list_array[250];
      *   } _XXOPFB_T;
      *-------------------------------------------------------
     D p_xxopfb        S               *
     D xxopfb_t        ds                  based(p_xxopfb)
     D  odp_type                      2A
     D  file_name                    10A
     D  lib_name                     10A
     D  splf_name                    10A
     D  splf_lib                     10A
     D  splf_num                      5I 0
     D  pgm_reclen                    5I 0
     D  xxopf_res1                    2A
     D  mbr_name                     10A
     D  xxopf_res2                    8A
     D  file_type                     5I 0
     D  xxopf_res3                    3A
     D  rows                          5I 0
     D  columns                       5I 0
     D  num_recs                     10I 0
     D  acc_type                      2A
     D  dup_indic                     1A
     D  src_indic                     1A
     D  xxopf_res4                   10A
     D  xxopf_res5                   10A
     D  vollbl_off                    5I 0
     D  maxblkrecs                    5I 0
     D  ovrflw_lin                    5I 0
     D  blkrec_inc                    5I 0
     D  xxopf_res6                    4A
     D  misc_flags                    1A
     D  req_dev                      10A
     D  fileopncnt                    5I 0
     D  xxopf_res7                    2A
     D  numbasedpf                    5I 0
     D  oth_flags                     1A
     D  xxopf_res8                    2A
     D  maxreclen                     5I 0
     D  ccsid                         5U 0
     D  moreflags                     1A
     D  xxopf_res9                    4A
     D  maxpgmdev                     5I 0
     D  numpgmdev                     5I 0
      ** we're cheating, here:
      **  this breaks V3R2 compatability...
      **devlistarr                  134A   dim(250)

      **-------------------------------------------------------
      *  _Rclose -- close an open record file
      *
      *   int _Rclose(_RFILE *fp);
      **-------------------------------------------------------
     D Rclose          PR            10I 0 ExtProc('_Rclose')
     D   fp                                like(RFILE) value


      **-------------------------------------------------------
      *  _Rdelete -- delete a record from file
      *
      *      _RIOFB_T *_Rdelete(_RFILE *fp);
      **-------------------------------------------------------
     D Rdelete         PR            10I 0 ExtProc('_Rdelete')
     D   fp                                like(RFILE) value


      **-------------------------------------------------------
      * _Rfeod -- Force End Of Data
      *
      * int _Rfeod(_RFILE *fp);
      *
      **-------------------------------------------------------
     D Rfeod           PR            10I 0 ExtProc('_Rfeod')
     D   fp                                like(RFILE) value


      **-------------------------------------------------------
      * _Rlocate -- Position to a record
      *
      * int _Rlocate(_RFILE *fp, void *key, int klen_rrn, int opts);
      *
      **-------------------------------------------------------
     D Rlocate         PR            10I 0 ExtProc('_Rlocate')
     D   fp                                like(RFILE) value
     D   key                           *   value
     D   klen_rrn                    10I 0 value
     D   opts                        10I 0 value


      **-------------------------------------------------------
      *  _Ropen -- open a record file for processing:
      *
      * _RFILE *_Ropen(const char * filename, const char * mode, ...);
      **-------------------------------------------------------
     D Ropen           PR              *   ExtProc('_Ropen')
     D   filename                      *   value options(*string)
     D   mode                          *   value options(*string)


      **-------------------------------------------------------
      ** _Ropnfbk -- get open feedback information:
      **
      ** _XXOPFB_T *_Ropnfbk(_RFILE *fp);
      **
      **-------------------------------------------------------
     D Ropnfbk         PR              *   ExtProc('_Ropnfbk')
     D   fp                                like(RFILE) value


      **-------------------------------------------------------
      * _Rrlslck -- Release record lock
      *
      * int _Rrlslck(_RFILE *fp);
      *
      **-------------------------------------------------------
     D Rrlslck         PR            10I 0 ExtProc('_Rrlslck')
     D   fp                                like(RFILE) value


      **-------------------------------------------------------
      *  _Rreadk -- read next record in file by key
      *      (i.e. this is similar to a CHAIN operation)
      **-------------------------------------------------------
     D Rreadk          PR              *   ExtProc('_Rreadk')
     D   fp                                like(RFILE) value
     D   buf                           *   value
     D   buf_size                    10U 0 value
     D   opts                        10I 0 value
     D   key                           *   value
     D   keylen                      10U 0 value


      **-------------------------------------------------------
      *  _Rreadf -- read first record in file
      *
      **-------------------------------------------------------
     D Rreadf          PR              *   ExtProc('_Rreadf')
     D   fp                                like(RFILE) value
     D   buf                           *   value
     D   buf_size                    10U 0 value
     D   opts                        10I 0 value


      **-------------------------------------------------------
      *  _Rreadn -- read next record in file
      *
      **-------------------------------------------------------
     D Rreadn          PR              *   ExtProc('_Rreadn')
     D   fp                                like(RFILE) value
     D   buf                           *   value
     D   buf_size                    10U 0 value
     D   opts                        10I 0 value


      **-------------------------------------------------------
      *  _Rreadp -- read previous record in file
      **-------------------------------------------------------
     D Rreadp          PR              *   ExtProc('_Rreadp')
     D   fp                                like(RFILE) value
     D   buf                           *   value
     D   buf_size                    10U 0 value
     D   opts                        10I 0 value


      **-------------------------------------------------------
      *  _Rreadl -- read last record in file
      *
      **-------------------------------------------------------
     D Rreadl          PR              *   ExtProc('_Rreadl')
     D   fp                                like(RFILE) value
     D   buf                           *   value
     D   buf_size                    10U 0 value
     D   opts                        10I 0 value


      **-------------------------------------------------------
      * _Rupdate -- update record
      *
      * _RIOFB_T *_Rupdate(_RFILE *fp, void *buf, size_t size);
      *
      **-------------------------------------------------------
     D Rupdate         PR              *   ExtProc('_Rupdate')
     D   fp                                like(RFILE) value
     D   buf                           *   value
     D   size                        10U 0 value


      **-------------------------------------------------------
      * _Rwrite -- add new record
      *
      * _RIOFB_T *_Rwrite(_RFILE *fp, void *buf, size_t size);
      *
      **-------------------------------------------------------
     D Rwrite          PR              *   ExtProc('_Rwrite')
     D   fp                                like(RFILE) value
     D   buf                           *   value
     D   size                        10U 0 value

</pre>

## == TESTPF.PF ===

<pre>




     A          R TESTR
     A            ACTIV          1A         TEXT('Active flag (0 - inactive, 1')
     A            CMPNO          3P         TEXT('Company number              ')
     A            PLTNO          2P         TEXT('Plant number                ')
     A            PRDNO         15A         TEXT('Product number              ')
     A            OPBAL         13P 3       TEXT('Opening balance - this perio')
     A            SERVU          5S 2       TEXT('Service level based on units')
     A            QTY            5B 2       TEXT('QTY')
     A            QTYF          17F 4       FLTPCN(*DOUBLE)
     A            CCYYMMDD        L         TEXT('DATE')
     A            HHMMSS          T         TEXT('TIME')
     A            DATTIM          Z         TEXT('DATE TIME')
     A            VTEXT        100A         VARLEN
     A                                      TEXT('VARIABLE TEXT')
     A            DESCP         30A         TEXT('Product description or name ')
     A            DESCP2        30A         TEXT('Product description or name ')
     A*                                     ALWNULL
     A          K ACTIV
     A          K CMPNO
     A          K PRDNO
     A          K OPBAL
     A          K SERVU

</pre>

## == TESTPF1.PF ===

<pre>

     A          R TESTR
     A            ACTIV          1A         TEXT('Active flag (0 - inactive, 1')
     A            CMPNO          3P         TEXT('Company number              ')
     A            PLTNO          2P         TEXT('Plant number                ')
     A            PRDNO         15A         TEXT('Product number              ')
     A            OPBAL         13P 3       TEXT('Opening balance - this perio')
     A            SERVU          5S 2       TEXT('Service level based on units')
     A            QTY            5B 2       TEXT('QTY')
     A            QTYF          17F 4       FLTPCN(*DOUBLE)
     A            CCYYMMDD        L         TEXT('DATE')
     A            HHMMSS          T         TEXT('TIME')
     A            DATTIM          Z         TEXT('DATE TIME')
     A            VTEXT        100A         VARLEN
     A                                      TEXT('VARIABLE TEXT')
     A            DESCP         30A         TEXT('Product description or name ')
     A            TXT1         500A         TEXT('TXT1  ')
     A            TXT2         500A         TEXT('TXT2  ')
     A            TXT3         500A         TEXT('TXT3  ')
     A            TXT4         500A         TEXT('TXT4  ')
     A          K ACTIV
     A          K CMPNO
     A          K PRDNO
     A          K OPBAL
     A          K SERVU

</pre>


## == TESTPF2.PF ===

<pre>

     A          R TESTR
     A            ACTIV          1A         TEXT('Active flag (0 - inactive, 1')
     A            CMPNO          3P         TEXT('Company number              ')
     A            PLTNO          2P         TEXT('Plant number                ')
     A            PRDNO         15A         TEXT('Product number              ')
     A            OPBAL         13P 3       TEXT('Opening balance - this perio')
     A            SERVU          5S 2       TEXT('Service level based on units')
     A            QTY            5B 2       TEXT('QTY')
     A            QTYF          17F 4       FLTPCN(*DOUBLE)
     A            CCYYMMDD        L         TEXT('DATE')
     A            HHMMSS          T         TEXT('TIME')
     A            DATTIM          Z         TEXT('DATE TIME')
     A            VTEXT        100A         VARLEN
     A                                      TEXT('VARIABLE TEXT')
     A            DESCP         30A         TEXT('Product description or name ')
     A            TXT1         500A         TEXT('TXT1  ')
     A            TXT2         500A         TEXT('TXT2  ')
     A            TXT3         500A         TEXT('TXT3  ')
     A            TXT4         500A         TEXT('TXT4  ')
     A            TXT5         500A         TEXT('TXT5  ')
     A            TXT6         500A         TEXT('TXT6  ')
     A            TXT7         500A         TEXT('TXT7  ')
     A            TXT8         500A         TEXT('TXT8  ')
     A          K ACTIV
     A          K CMPNO
     A          K PRDNO
     A          K OPBAL
     A          K SERVU

</pre>

## == TESTPFA.PF ===

<pre>




     A          R TESTR
     A            ACTIV          1A         TEXT('Active flag (0 - inactive, 1')
     A            CMPNO          3P         TEXT('Company number              ')
     A            PLTNO          2P         TEXT('Plant number                ')
     A            PRDNO         15A         TEXT('Product number              ')
     A            OPBAL         13P 3       TEXT('Opening balance - this perio')
     A            SERVU          5S 2       TEXT('Service level based on units')
     A            QTY            5B 2       TEXT('QTY')
     A            QTYF          17F 4       FLTPCN(*DOUBLE)
     A            CCYYMMDD        L         TEXT('DATE')
     A            HHMMSS          T         TEXT('TIME')
     A            DATTIM          Z         TEXT('DATE TIME')
     A            VTEXT        100A         VARLEN
     A                                      TEXT('VARIABLE TEXT')
     A            DESCP         30A         TEXT('Product description or name ')
     A            DESCP2        30A         TEXT('Product description or name ')

</pre>
