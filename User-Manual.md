This is **User Manual** for Scaling_KNN's parameters
<br><br>
### Scaling_KNN

> _method_ **Scling_KNN**(_data=data, feature=feature_list, target=target, scaling='standard', test_size=0.2, n_neighbors=5_)

Supports three methods of scaling('standard', 'robust', 'minmax'). <br>
Implemets the k-nearest neighbors vote.
<br><br>
***
**Parameters:**
***
* **data : _DataFrame_**<br>
    DataFrame to apply in Scaling_KNN.

* **feature : _list of feature_**<br>
    Feature list in DataFrame. Put the list of features.
* **target : _list of target_**<br>
    Target list to in DataFrame. Put the target feature. Only one target is available.
* **scaling : _{'standard', 'robust', 'minmax'}_**<br>
    Scaling is possible for three values:
    * 'standard' : standard scaling
    * 'robust' : robust scaling
    * 'minmax' : minmax scaling
* **test_size : _int_**<br>
    This function supports train_test_split. Put the size of test_size you want.
* **n_neighbors : _int_**<br>
    This function use KNN algorithm. Put the number of neighbors to use for kneighbors queries.
<br><br>
***
**Returns:**
***

* **target : _target_name_**<br>
    Target name as a result of Scaling_KNN.
* **train accuracy : _accuracy score for train set_**<br>
    Result of accuracy score of train set
* **test accuracy : _accuracy score for test set_**<br>
    Result of accuracy score of test set
<br><br>
***
**Examples**
***

Code:

    data = pd.DataFrame('example.csv')
    feature_list = ['T01_SBP', 'T01_DBP', 'T01_HBA1C', 'T01_GLU0', 'T01_TCHL', 'T01_HDL']
    target = ['T01_HLIQFQ']
    scaling = 'minmax'
    test_size = 0.2
    n_neighbors = 6
    Scaling_KNN(data, feature_list, target, scaling, test_size, n_neighbors)

Output:
    
    T01_HLIQFQ
    KNN Accuracy:
    0.9777936962750716
    0.9713467048710601




    
