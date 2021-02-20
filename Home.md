Welcome to the Balancas wiki!

# Food Bank Campaigns
Two times per year the food bank implements their food donation campaign. This happens in May and December. People are invited to donate food when they go to the supermarket, and that food is then delivered to the food bank where it is stored. The food bank needs to track the weight of deliveries for reporting and controlling. The food is weighted at the entrance of the warehouse (front scale), and at the back after it is split per [food](#Product-Catalogue) (back scale).

# Overview of current process
The vans that collect donations from the supermarkets unload the contents to crates. These crates then wait to be weight and enter the "triage" process.

<img src="https://github.com/banco-alimentar/Balancas/blob/main/Wiki/Images/20190525_152432.jpg" width="600" alt="Crates at warehouse entrance" />

According to where the van came from, a label is attached to the crate identifying the supermarket and it's internal code.

<img src="https://github.com/banco-alimentar/Balancas/blob/main/Wiki/Images/20190525_152442.jpg" width="600" alt="Crates with label" />

These labels are previously created and need to be ready to be added to the crate:

<img src="https://github.com/banco-alimentar/Balancas/blob/main/Wiki/Images/20190525_153211.jpg" width="400" alt="label" />

The crates are then brought to the weight station for measurement. We can measure one at a time, or two at once

<img src="https://github.com/banco-alimentar/Balancas/blob/main/Wiki/Images/20190525_170115.jpg" width="300" alt="One crate" />
<img src="https://github.com/banco-alimentar/Balancas/blob/main/Wiki/Images/20190525_171923.jpg" width="300" alt="Two Crates" />

The volunteer that is managing the weight station uses a 10+ year old desktop software developed in VB6 that takes the input of the weight and the supermarket:

<a href="https://github.com/banco-alimentar/Balancas/blob/main/Wiki/Images/20190525_154800.jpg"><img src="https://github.com/banco-alimentar/Balancas/blob/main/Wiki/Images/20190525_154800.jpg" width="300" alt="Software" target="_blank"/></a>

The person needs to look at the scale and check the weight, and according to the type of crate, needs to calculate the net weight, deducting the weight of the crate which depends on it's type:

<img src="https://github.com/banco-alimentar/Balancas/blob/main/Wiki/Images/20190525_164614.jpg" width="300" alt="Software" />

The crate then goes to the _triage corridor_ and all it's contents are split per type of food. Rice to one side, sugar to another, etc. At the other side of the _triage corridor_ we have crates with one type of food, that also need to be weighted.

<img src="https://github.com/banco-alimentar/Balancas/blob/main/Wiki/Images/20190525_183816.jpg" width="300" alt="Software" />

For the "Back Scale", the volunteers use an [Excel file](https://github.com/banco-alimentar/Balancas/blob/main/Wiki/Files/Dezembro_2018_%20Etiquetas.BalancaFundo.zip) to track the weights, to produce the summary label to be attached to the crate and to report the total amounts per food type. 

Once again the crate is weighted on the scale, the weight is added to the excel, and the excel is used to produce a label that is printed and attached to the crate that will then go to storage.

<img src="https://github.com/banco-alimentar/Balancas/blob/main/Wiki/Images/WeightFundo.png" width="500" alt="Back Scale Label" />

# Project to develop
The goal is to modernize the whole process, with the development of a new software solution and improved processes.

## Requirements
* Authenticate users against Azure AD of the food bank. Authorization based on AD group.
* Add data by
  * input weight, supermarket code and crate type
  * [Option] Using [Microsoft Custom Vision](https://azure.microsoft.com/en-us/services/cognitive-services/custom-vision-service/) - take a picture of the crate and the scale and automatically depict the QR code, the number on the scale and the type of crate.
* be able to update latest inputs by this user.
* Reporting - Publicly available
  * Total weight from front scale, for this campaign
  * Total weigth per supermarket, per day, per campaign.
  * Total weight per food type, per day, per campaign.
* Settings page should allow to
  * manage crate weights (that need to be deducted from weight in order to get the net weight).



### Nice to have

## Technology
The project should be developed in PowerApps, or Xamarin so it works on Mobile phones (to reduce the need to have a working PC for the front scale).
Database is Azure SQL.


### Data input
### Use of QR codes
### Reporting
- realtime view of total weight of this campaign, so it can be projected at the warehouse.

# Data Catalogues
## Supermarkets
|Code|Supermarket Name (in Portuguese)|
|---|---|
|1|"Continente - Bom Dia"|
|2|Continente Loures|
|	3	|	Continente Oeiras	|
|	4	|	Continente Telheiras	|
|	5	|	Continente Amadora	|
|	6	|	Continente Cascais	|
|	7	|	Continente Colombo	|
|	8	|	Continente Vasco da Gama	|
|	10	|	Corte Inglês	|
|	11	|	Pingo Doce Hiper Bela Vista	|
|	12	|	Pingo Doce Loures	|
|	13	|	Pingo Doce Póvoa St. Adrião	|
|	15	|	Pingo Doce Hiper Telheiras	|
|	16	|	Pingo Doce Venda Nova	|
|	17	|	Intermarché Cacém	|
|	18	|	Intermarché Massamá	|
|	20	|	Jumbo Alfragide	|
|	21	|	Jumbo Alverca	|
|	22	|	Jumbo Cascais	|
|	25	|	LIDL Amadora/Venda Nova	|
|	26	|	LIDL Cascais/Alcoitão	|
|	27	|	LIDL Cascais/Fontainhas	|
|	28	|	LIDL Cascais/Rebelva	|
|	29	|	LIDL Cascais/Tires	|
|	30	|	LIDL Cascais/Torre	|
|	31	|	LIDL Loures/Portela	|
|	32	|	LIDL Mafra	|
|	33	|	LIDL Odivelas - H. Chaimite	|
|	35	|	LIDL Lisboa - Coronel Galhardo	|
|	36	|	LIDL Sintra/Massamá Norte	|
|	37	|	LIDL Sintra/Mem Martins	|
|	39	|	LIDL Vila Franca de Xira	|
|	40	|	LIDL Lisboa - Xabregas	|
|	41	|	Continente - Modelo Mafra	|
|	42	|	"Continente - Modelo
"	|
|	43	|	"Continente - Modelo
"	|
|	44	|	"Continente - Modelo
"	|
|	45	|	Jumbo Amoreiras	|
|	46	|	Pingo Doce Agualva/Cacém	|
|	47	|	Pingo Doce Alapraia (CC)	|
|	48	|	Pingo Doce Alcântara	|
|	49	|	Pingo Doce Alfragide	|
|	50	|	Pingo Doce Algés	|
|	51	|	Pingo Doce Alto da Barra (CC)	|
|	52	|	Pingo Doce Alvalade - João Saraiva	|
|	53	|	Pingo Doce Alverca (C.C.)	|
|	54	|	Pingo Doce Amadora	|
|	55	|	Pingo Doce Av. 5 Outubro	|
|	56	|	Pingo Doce Av. E.U.A	|
|	57	|	Pingo Doce Av. Paris	|
|	59	|	Pingo Doce Boa Hora	|
|	60	|	Pingo Doce Cacém (cc)	|
|	61	|	Pingo Doce - Francisco Metrass -Campo Ourique	|
|	62	|	Pingo Doce Campo Santana	|
|	63	|	Pingo Doce Campolide	|
|	64	|	Pingo Doce Carcavelos 1	|
|	65	|	Pingo Doce Carcavelos 2 (cc)	|
|	66	|	Pingo Doce Carnaxide	|
|	68	|	Pingo Doce Cascais Villa	|
|	69	|	Pingo Doce Encosta do Sol (cc)	|
|	70	|	Pingo Doce Conde Sabugosa	|
|	71	|	Pingo Doce Duque D'Ávila	|
|	72	|	Pingo Doce Estrada da Luz	|
|	73	|	Pingo Doce Ferreira Borges	|
|	76	|	Pingo Doce Graça	|
|	77	|	Pingo Doce Lapa	|
|	78	|	Pingo Doce Linda a Velha	|
|	79	|	Pingo Doce Lumiar	|
|	80	|	Pingo Doce Massamá 1	|
|	81	|	Pingo Doce Mem Martins 1	|
|	82	|	Pingo Doce Miraflores (CC)	|
|	83	|	Pingo Doce Odivelas	|
|	84	|	Pingo Doce Oeiras/Palmeiras (CC)	|
|	85	|	Pingo Doce Olaias (CC)	|
|	86	|	Pingo Doce Olivais 1 Shopping	|
|	87	|	Pingo Doce Paço D'Arcos	|
|	88	|	Pingo Doce Parede	|
|	89	|	Pingo Doce Parque Europa	|
|	90	|	Pingo Doce Queluz 1	|
|	91	|	Pingo Doce Rebelva	|
|	92	|	Pingo Doce Reboleira	|
|	93	|	Pingo Doce Restelo	|
|	94	|	Pingo Doce Rinchoa (cc)	|
|	95	|	Pingo Doce Sassoeiros	|
|	96	|	Pingo Doce Sintra Portela	|
|	97	|	Pingo Doce Tomás Ribeiro	|
|	98	|	Pingo Doce Vila F.Xira	|
|	100	|	Saloio	|
|	101	|	Suportel	|
|	102	|	LIDL  R.José Rodrigues Miguéis	|
|	103	|	Pingo Doce Almirante Reis	|
|	104	|	Pingo Doce Sacavém 2	|
|	105	|	Pingo Doce S. Marcos	|
|	107	|	Pingo Doce Odivelas - Freixinho	|
|	108	|	Pingo Doce Sto.António Cavaleiros	|
|	109	|	Pingo Doce S.Domingos de Rana	|
|	110	|	Pingo Doce Vialonga	|
|	111	|	Pingo Doce Hiper Odivelas	|
|	112	|	Continente Bom Dia Oeiras	|
|	114	|	"Continente- Bom Dia
"	|
|	115	|	SuperCor Beloura (CC)	|
|	116	|	Intermarché Arruda dos Vinhos	|
|	117	|	Pingo Doce S.Bento	|
|	118	|	Pingo Doce Damaia	|
|	119	|	Pingo Doce Queijas	|
|	121	|	"Continente - Bom Dia
"	|
|	122	|	"Intermarché
"	|
|	123	|	"Continente - Bom Dia
"	|
|	124	|	Continente Loures Shopping (CC)	|
|	126	|	"Pingo Doce
"	|
|	127	|	LIDL Mira Sintra	|
|	128	|	"Pingo Doce Alverca
"	|
|	129	|	"Intermarché
"	|
|	130	|	"Continente - Bom Dia
"	|
|	131	|	"Continente - Modelo
"	|
|	133	|	Pingo Doce Mem Martins 2	|
|	134	|	Supermercado Spar - Ericeira	|
|	135	|	Vip Supermercados	|
|	148	|	"Pingo Doce - 
"	|
|	149	|	"Pingo Doce
"	|
|	150	|	Pingo Doce Bobadela	|
|	151	|	MiniPreço Cascais Parking	|
|	152	|	Sodi Carregado Superm. Lda	|
|	153	|	"Continente - Bom Dia
"	|
|	155	|	Pingo Doce Alenquer	|
|	156	|	Jumbo Amadora (Dolce Vita)	|
|	157	|	Intermarché de Mafra	|
|	159	|	Minipreço Linda-a-Velha	|
|	160	|	Lidl Mafra Malveira	|
|	162	|	Pingo Doce Stª Apolónia	|
|	163	|	Leclerc Bobadela	|
|	164	|	Leclerc Cascais	|
|	165	|	Supercor Parque Nações	|
|	166	|	"Lidl Lisboa - 
"	|
|	167	|	Lidl Lisboa - R. José Farinha	|
|	168	|	Lidl Lisboa - R. José Farinha	|
|	169	|	Lidl Mercado de Alcântara	|
|	170	|	Lidl Mafra Ericeira	|
|	171	|	Minipreço Saraiva Carvalho	|
|	172	|	Pingo Doce Cais do Sodré	|
|	173	|	Supermercado Spar - Ericeira (S. Sebastião)	|
|	174	|	Supermercados Europa	|
|	175	|	"Minipreço
"	|
|	176	|	"Continente - Modelo
"	|
|	178	|	"Pingo Doce
"	|
|	179	|	Intermarché da Abrigada	|
|	180	|	Pingo Doce Grão Vasco	|
|	181	|	Intermarché da Merceana	|
|	182	|	Pingo Doce Melvin Jones	|
|	183	|	Pingo Doce Forte da Casa	|
|	184	|	Lidl Terrugem/Sintra	|
|	185	|	Lidl Alenquer	|
|	186	|	Pingo Doce Massamá 2	|
|	187	|	Aldi Carregado	|
|	188	|	Pingo Doce Torres da Luz	|
|	189	|	Pingo Doce Expo Norte	|
|	191	|	Pingo Doce Largo do Rato	|
|	192	|	Continente - Modelo Tires	|
|	195	|	Pingo Doce Alvide	|
|	196	|	Makro - Alfragide	|
|	197	|	Makro - Cascais	|
|	200	|	Lidl Moscavide	|
|	201	|	Pingo Doce Chão do Loureiro	|
|	202	|	Pingo Doce Vialonga 2	|
|	203	|	"Minipreço Belas Parking 
"	|
|	206	|	Supercor Restelo	|
|	207	|	Lidl Lisboa - Av. Lusíada	|
|	208	|	Lidl Cascais - Sassoeiros	|
|	209	|	Loja da Amélia (Ericeira)	|
|	211	|	Pingo Doce Campo Pequeno (CC)	|
|	212	|	Continente Mafra	|
|	214	|	Pingo Doce Sobralinho	|
|	215	|	Minipreço Queluz	|
|	216	|	Lidl Alverca	|
|	217	|	Lidl Odivelas - Soares dos Reis	|
|	218	|	Minipreço Sobral de Monte Agraço	|
|	219	|	"Continente - Bom Dia
"	|
|	220	|	Superm. Ten to Ten - Telheiras	|
|	223	|	"Continente - Bom Dia
"	|
|	224	|	Lidl Amadora - Venteira	|
|	225	|	"Continente - Bom Dia
"	|
|	226	|	Pingo Doce - Alvalade (CC)	|
|	227	|	Pingo Doce - Mafra	|
|	228	|	Intermarché V. Franca Xira	|
|	230	|	Continente Bom Dia Alvalade	|
|	231	|	Minipreço Buraca	|
|	232	|	Minipreço Benfica-R. Jorge Barradas	|
|	233	|	Continente - Bom Dia Caneças	|
|	234	|	Minipreço Amadora 2	|
|	235	|	Continente - Bom Dia Amadora	|
|	237	|	Continente Modelo Cacém	|
|	239	|	Lidl Oeiras - Linda-a-Velha 2	|
|	240	|	Pingo Doce Mem Martins - António Feijó	|
|	241	|	Minipreço Olivais II	|
|	244	|	Pingo Doce Olivais 2 - Lisboa	|
|	245	|	Pingo Doce Cavaleira	|
|	246	|	Hipermercado Jumbo de Sintra	|
|	247	|	Minipreço Quinta da Cavaleira	|
|	248	|	Continente - Bom Dia Póvoa Stª Iria	|
|	250	|	Pingo Doce Expo Sul	|
|	251	|	Continente Carregado	|
|	252	|	Intermarché Vialonga	|
|	253	|	Continente Bom Dia Parede 2	|
|	254	|	Continente Bom Dia Arruda Vinhos	|
|	255	|	Pingo Doce Póvoa Stª Iria	|
|	256	|	"Pingo Doce Póvoa Stª Iria 2
"	|
|	257	|	Supermercados Aldi - Telheiras	|
|	258	|	Continente - Bom Dia Ericeira	|
|	260	|	Intermarché S. João do Estoril	|
|	262	|	Minipreço Massamá II	|
|	264	|	Minipreço Venda Nova	|
|	265	|	Minipreço Póvoa Stº Adrião	|
|	266	|	Minipreço Graça	|
|	268	|	Minipreço Marvila	|
|	270	|	Minipreço Loures	|
|	271	|	Minipreço Sacavém	|
|	273	|	Minipreço Vialonga	|
|	281	|	Minipreço Fitares	|
|	283	|	Intermarché Ericeira	|
|	284	|	Continente- Bom Dia Barbosa do Bocage	|
|	285	|	Lidl Linhó	|
|	286	|	Aldi Loures Flamenga	|


## Product Catalogue
|Code|Product Name (in Portuguese)|
|---|---|
|1|AÇÚCAR|
|	2	|	ARROZ	|
|	3	|	AZEITE	|
|	4	|	BACALHAU	|
|	5	|	BATATAS	|
|	6	|	BATATAS FRITAS	|
|	7	|	BOLACHAS	|
|	8	|	BOLOS	|
|	9	|	CAIXAS BRANCAS - DIVERSOS CAMPANHA	|
|	10	|	CAIXAS BRANCAS - DIVERSOS CAMP. CONG.	|
|	11	|	CAIXAS BRANCAS - DIVERSOS CAMP. FRIO	|
|	12	|	CEREAIS	|
|	13	|	CHARCUTARIA ENLATADA	|
|	14	|	COMIDA BÉBÉ	|
|	15	|	CONSERVAS DE PEIXE	|
|	16	|	ESPARGUETE	|
|	17	|	FARINHA	|
|	18	|	FRUTA EM CONSERVA	|
|	19	|	LEG. DIVERSAS CONSERVA	|
|	20	|	LEGUMINOSAS ENLATADAS	|
|	21	|	LEGUMINOSAS SECAS	|
|	22	|	LEITE	|
|	23	|	LEITE COM 	|
|	24	|	MARMELADA, DOCES e GELÉIA	|
|	25	|	MASSA GROSSA DIVERSA	|
|	26	|	MASSINHAS	|
|	27	|	ÓLEO	|
|	28	|	PÃO	|
|	29	|	PRODUTOS DE HIGIENE	|
|	30	|	REFRIGERANTES	|
|	31	|	SAL	|
|	32	|	SOPAS LÍQUIDAS	|
