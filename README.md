VERSION ""

NS_ :

BS_:

BU_: RADIO RAISE ADAK

BO_ 256 Radio_Comando: 8 RADIO
 SG_ Volume : 0|8@1+ (1,0) [0|100] "" RAISE
 SG_ Fonte : 8|8@1+ (1,0) [0|5] "" RAISE
 SG_ Estado : 16|8@1+ (1,0) [0|1] "" RAISE

BO_ 257 Raise_Interpretacao: 8 RAISE
 SG_ Volume_ADAK : 0|8@1+ (1,0) [0|100] "" ADAK
 SG_ Fonte_ADAK : 8|8@1+ (1,0) [0|5] "" ADAK
 SG_ Comando_Recebido : 16|8@1+ (1,0) [0|1] "" ADAK

BO_ 258 ADak_Resposta: 8 ADAK
 SG_ Tela_Atualizada : 0|8@1+ (1,0) [0|1] "" RADIO
 SG_ Volume_Exibido : 8|8@1+ (1,0) [0|100] "" RADIO
 
