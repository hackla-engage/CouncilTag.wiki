# CouncilTag

We want to simplify following council meeting topics.

**Source Data API endpoints:**
* For Santa Monica:
    * To get the full outline of a meeting:
        * http://santamonicacityca.iqm2.com/api/Meeting/{MEETING_ID}/Outline
    * To get a document from the Outline:
        * http://santamonicacityca.iqm2.com/api/MeetingDoc/{REFERENCED_ID}
    * Sample Staff report (meeting 1059):
        * http://santamonicacityca.iqm2.com/Citizens/Detail_LegiFile.aspx?Frame=&MeetingID=1059&MediaPosition=&ID=1754&CssClass
    * Getting the title of that document (1754):
        * http://santamonicacityca.iqm2.com/api/MeetingDoc/1754 

**Parsed Data API**
    * Get all agenda items
        * http://counciltag.shariqtorres.name/api/agendas/?format=json

**Ideas for tagging:**
* word2vec -- Google's model --[Pretrained model](http://mccormickml.com/2016/04/12/googles-pretrained-word2vec-model-in-python/)
* bag of words + TF-IDF
* fastText (facebook) https://arxiv.org/pdf/1607.01759.pdf
