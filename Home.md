Migration of SDK-2 -> SDK3

Testing read-write data with mix versions.
Basic test:
SDK-2 writes -> SDK-3 reads: This scenario is the most common, as all stored data was stored via SDK-2
SDK-3 writes -> SDK-2 reads: This scenario for the transition period. Some service was upgraded, while other still hasn't.
SDK-3 writes -> SDK-3 reads: This scenario will be more and more common as upgraded services stores new data

Issue #1:
We have utility method, that stores string data to CB using LegacyDocument, which is called in many places.
We tried to replace LegacyDocument with RawStringTranscoder, and we have found an issue in the following case.

In some cases the data is string, and in other cases it is json.
It turns out that in some cases, the reading of the data is done via JsonStringDocument.

In this case, we found issue in the tests with whenSDK-3 writes -> SDK-2 reads

