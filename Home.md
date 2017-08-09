# CouncilTag

We want to simplify following council meeting topics.

**API endpoints:**
* For Santa Monica:
    * To get the full outline of a meeting:
        * http://santamonicacityca.iqm2.com/api/Meeting/{MEETING_ID}/Outline
    * To get a document from the Outline:
        * http://santamonicacityca.iqm2.com/api/MeetingDoc/{REFERENCED_ID}

**Ideas for tagging:**
* word2vec -- Google's model --[Pretrained model](http://mccormickml.com/2016/04/12/googles-pretrained-word2vec-model-in-python/)
* bag of words + TF-IDF

