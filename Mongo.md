Storage s = loyal.getUserById("11006");
for (JSONDocument jsonDocument : s.getJsonDocList()){
System.out.println("<<<<<<<<<<<<<@@@@@@@@@@@@@@@@>>>>>>>>>>>>>>");
JSONObject jsonObject = new JSONObject(jsonDocument.getJsonDoc());
System.out.println(jsonObject.optDouble("earnPoints"));
}

------------------------------------------------------------------------------------------------------------------------