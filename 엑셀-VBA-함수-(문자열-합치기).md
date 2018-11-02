``Function makeQuery(cell As Range)``
    ``selectQ = "select count(*) from crawleddatadb.t_president_petitions WHERE ("``
    ``contentQ = "content like '%"``
    ``ORQ = "%' OR "``
    ``titleQ = "title like '%"``
    ``openQ = "("``
    ``closeQ = "%')"``
    ``ANDQ = "AND"``
    
    ``backQ = "%') AND (content like '%불편%' OR content like '%불만%' OR content like '%짜증%' OR content like '%고충%' OR content:'%변경%' OR content:'%개선%' OR content:'%바뀌%' OR content:'%바꾸%')"``
    ``MidNOTQ = "',"``
    ``FinalNOTQ = "')"``
    ``finalQ = ";"``
    
    ``Flag = 0``
    
    ``addr = cell.Address``

    ``rightValue = Range(addr).Column``
    ``leftValue = Range(addr).Row``
    
    ``Queryelement = Cells(leftValue, rightValue).Value``
    ``colorValue = Cells(leftValue, rightValue).Interior.ColorIndex``
    
    ``resultValue = selectQ``
    
``'    Queryelement = Cells(leftValue, rightValue).Value``
    
``'    resultValue = resultValue + contentQ + Queryelement + ORQ + titleQ + Queryelement``
    
    ``Do While Not Queryelement = Empty``
        ``If colorValue = 24 Then``
            ``rightValue = rightValue + 1``
   
        ``ElseIf colorValue = -4142 Then``
            
            ``If Flag = 1 Then``
                ``resultValue = resultValue + "%' OR "``
            ``End If``
            
            ``resultValue = resultValue + contentQ + Queryelement + ORQ + titleQ + Queryelement``
            ``rightValue = rightValue + 1``
            ``Flag = 1``
       
        ``ElseIf colorValue = 19 Then``
            
            ``If Flag = 1 Then``
                ``resultValue = resultValue + "%') AND ("``
            ``ElseIf Flag = 2 Then``
                ``resultValue = resultValue + "%' OR "``
            
            ``End If``
            
            ``resultValue = resultValue + contentQ + Queryelement + ORQ + titleQ + Queryelement``
            ``rightValue = rightValue + 1``
            ``Flag = 2``
            
        ``ElseIf colorValue = 35 Then``
          
            ``If Flag = 1 Or Flag = 2 Then``
                ``resultValue = resultValue + backQ + " AND NOT content IN('"``
            ``ElseIf Flag = 3 Then``
                ``resultValue = resultValue + MidNOTQ``
            
            ``End If``
            
            ``resultValue = resultValue + Queryelement``
            ``rightValue = rightValue + 1``
            ``Flag = 3``
        
        ``End If``
        
        ``Queryelement = Cells(leftValue, rightValue).Value``
        ``colorValue = Cells(leftValue, rightValue).Interior.ColorIndex``
       
``'        If rightValue > 7 Then Exit Do``
        
    ``Loop``
``'    If Flag = 3 Then``
``'        resultValue = resultValue + FinalNOTQ + finalQ``
    ``If Flag = 1 Or Flag = 2 Then``
        ``resultValue = resultValue + backQ + finalQ``
    ``ElseIf Flag = 3 Then``
        ``resultValue = resultValue + "')" + finalQ``
    ``End If``
    
    ``makeQuery = resultValue``

``End Function``