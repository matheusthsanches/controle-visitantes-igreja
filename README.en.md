# Church visitor tracker

[Português](README.md) | **English**

A system for registering and following up with church visitors, built with Google Sheets, Google Forms and Google Apps Script. It shows who came for the first time, who came back and who still needs a follow-up visit from the team.

Built by a team of two for a university extension course (Atividades de Extensão II) in the Systems Analysis and Development program at UNIP, Brazil, in the second half of 2026. It started from a request by a local church.

> **Privacy:** every name, phone number and record in this repository is fictitious. The church is not identified.

The spreadsheet and the screenshots are in Portuguese, the language of the people who use the system.

![Dashboard with indicators and charts](prints/painel.png)

## The problem

The pastor wanted to organize the records of members and visitors and be able to answer simple questions:

- How many new visitors arrive each month?
- Who came back, and who keeps attending?
- Who has already received a follow-up visit, and who still needs one?
- Who decided to accept Jesus or was baptized?

## Features

- **Welcome form:** visitors enter their details and consent to their use.
- **Records with an ID:** each person has a single record in the People sheet.
- **Attendance history:** one row per person for each service or event.
- **Automatic status:** first visit, returned or regular.
- **Visit alert:** highlights in red who needs a follow-up.
- **Quick search:** by part of the name or by phone number.
- **Dashboard:** indicators and charts that update automatically.

## Technologies

- Google Sheets (the first version was built in Excel)
- Google Forms
- Google Apps Script (JavaScript)
- Formulas: `COUNTIF`, `COUNTIFS`, `MAXIFS`, `INDEX`, `MATCH`, `IF`

## How it works

| Sheet name | Meaning |
|---|---|
| Pessoas | People |
| Presenças | Attendance |
| Acompanhamento | Follow-up visits |
| Buscar | Search |
| Painel | Dashboard |

```mermaid
flowchart LR
    A[Google Forms] --> B[Apps Script]
    B --> C[People]
    B --> D[Attendance]
    D --> C
    E[Follow-up visits] --> C
    C --> F[Search]
    C --> G[Dashboard]
```

The sheets are linked by the person's ID. The formulas below come from row 2 of the People sheet (`Pessoas`).

**Attendance count:** counts how many times the ID appears in the Attendance sheet.

```
=IF($A2="","",COUNTIF(Presenças!$C$2:$C$1000,$A2))
```

**Status:** depends on the attendance count.

```
=IF($A2="","",IF($F2="Membro","Membro",IF($N2=0,"Sem presença",IF($N2=1,"1ª vez",IF($N2<4,"Retornou","Frequente")))))
```

| Attendance | Status in the sheet | Meaning |
|---|---|---|
| 0 | Sem presença | No attendance |
| 1 | 1ª vez | First visit |
| 2 or 3 | Retornou | Returned |
| 4 or more | Frequente | Regular |

People who are already members always appear as "Membro" (member).

**Alert:** asks for a visit when the visitor has accepted Jesus or has attended at least twice, and there is no record yet in the Follow-up visits sheet.

```
=IF($A2="","",IF($F2="Membro","",IF($Q2>0,"Visitado",IF(OR($I2="Sim",$N2>=2),"PRECISA DE VISITA","Aguardando"))))
```

The possible results are "PRECISA DE VISITA" (needs a visit), "Visitado" (visited) and "Aguardando" (waiting).

### Form automation

In the version used in practice, each form submission triggers a script that:

1. looks for the person by full name, ignoring accents, letter case and extra spaces;
2. reuses the ID of someone already registered or creates a new one;
3. records the attendance with the date and the service;
4. emails the team when someone who had already visited says they do not attend any church.

The script uses `LockService` to process one submission at a time and reduce the risk of duplicate IDs. The code is not in this repository yet.

## Trying the sample spreadsheet

1. Download [planilha-exemplo.xlsx](planilha-exemplo.xlsx).
2. Open it in Excel, or upload it to Google Drive and open it with Google Sheets.
3. In the **Buscar** (Search) sheet, type `Gabriela` or `(00) 90000-0004` in the yellow cell.
4. In the **Acompanhamento** (Follow-up visits) sheet, record a visit for ID 3. In the **Pessoas** (People) sheet, the alert changes from "PRECISA DE VISITA" to "Visitado".

The sample spreadsheet is the base version, with the formulas and the dashboard. It does not include the form or the script, so attendance is entered by hand.

## Screenshots

The spreadsheet images were generated from the sample file.

**People** (the columns are split into two parts to make them easier to read)

![People sheet](prints/pessoas.png)

**Attendance**

![Attendance sheet](prints/presencas.png)

**Follow-up visits**

![Follow-up visits sheet](prints/acompanhamento.png)

**Search**

![Search sheet](prints/buscar.png)

**Welcome form** (excerpt)

![Welcome form](prints/formulario.png)

## Authors

College project developed together by:

- [matheusthsanches](https://github.com/matheusthsanches)
- [aquimpbgamer12345-cloud](https://github.com/aquimpbgamer12345-cloud)

## My role

I organized the spreadsheet, structured the records, set up the search by name and phone number, and wrote the instructions for using the sheets. My teammate, [aquimpbgamer12345-cloud](https://github.com/aquimpbgamer12345-cloud), set up the form and handled the Apps Script automation. We did the planning, the testing and the presentation to the church together.

## What I learned

- **Choose carefully what identifies each record.** In testing, using the phone number merged members of the same family into one record. We switched to the full name.
- **Test with data that resembles real use.** That is how we noticed old rows inflating the attendance count.
- **Take care of personal data from the start.** The form explains why the data is collected and requires consent.

## Next steps

- Publish the Apps Script code.
- Handle abbreviated or misspelled names, which can currently create a second record.
