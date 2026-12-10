

# Enviroment
Enviroment python 3.12



# tensorflow errors

## Error
```
ukbb_cardiac/common/deploy_network.py", line 25, in <module>
    FLAGS = tf.app.flags.FLAGS
            ^^^^^^
```
## Solution:
replace 
```

#and replace all
tf.app
#with
tf.compat.v1.app
```

## Error

###
```
/ukbb_cardiac/common/deploy_network.py", line 45, in <module>
    with tf.Session() as sess:
         ^^^^^^^^^^
AttributeError: module 'tensorflow' has no attribute 'Session'. Did you mean: 'version'?
```

## Solution
Replace 
```
#replace all tf.Session with

tf.compat.v1.Session()
```


## Error
```
/ukbb_cardiac/common/deploy_network.py", line 46, in <module>
    sess.run(tf.global_variables_initializer())
             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
AttributeError: module 'tensorflow' has no attribute 'global_variables_initializer'
```

## Solution
```
tf.compat.v1.global_variables_initializer()
```


## Error

```
/ukbb_cardiac/common/deploy_network.py", line 49, in <module>
    saver = tf.train.import_meta_graph('{0}.meta'.format(FLAGS.model_path))
            ^^^^^^^^^^^^^^^^^^^^^^^^^^
AttributeError: module 'tensorflow._api.v2.train' has no attribute 'import_meta_graph'
```

## Solution
Replace with
```
tf.compat.v1.train.import_meta_graph()
```
# nibabel errors
```
ukbb_cardiac/common/deploy_network.py", line 82, in <module>
    image = nim.get_data()
            ^^^^^^^^^^^^^^

/lib/python3.12/site-packages/nibabel/deprecator.py", line 211, in deprecated_func
    raise exception(message)
nibabel.deprecator.ExpiredDeprecationError: get_data() is deprecated in favor of get_fdata(), which has a more predictable return type. To obtain get_data() behavior going forward, use numpy.asanyarray(img.dataobj).

- deprecated from version: 3.0
- Raises :class:`~nibabel.deprecator.ExpiredDeprecationError` as of version: 5.0
```

## Solution
replace 
```
nim.get_data() with np.asanyarray(nim.dataobj)
```


## Error
``` 
/ukbb_cardiac/short_axis/eval_ventricular_volume.py", line 51, in <module>
    seg = nib.load(seg_name).get_data()
          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
/ukbb_cardiac/lib/python3.12/site-packages/nibabel/deprecator.py", line 211, in deprecated_func
    raise exception(message)
nibabel.deprecator.ExpiredDeprecationError: get_data() is deprecated in favor of get_fdata(), which has a more predictable return type. To obtain get_data() behavior going forward, use numpy.asanyarray(img.dataobj).

- deprecated from version: 3.0
- Raises :class:`~nibabel.deprecator.ExpiredDeprecationError` as of version: 5.0
```

## Solution
``` 
#replace 
nib.load(seg_name).get_data()
#with
np.asanyarray(nib.load(seg_name).dataobj)
```
## Error
```
/long_axis/eval_atrial_volume.py", line 62, in <module>
    seg_la_2ch = nim_2ch.get_data()
                 ^^^^^^^^^^^^^^^^^^
  File "/home/bdbotond/anaconda3/envs/ukbb_cardiac/lib/python3.12/site-packages/nibabel/deprecator.py", line 211, in deprecated_func
    raise exception(message)
nibabel.deprecator.ExpiredDeprecationError: get_data() is deprecated in favor of get_fdata(), which has a more predictable return type. To obtain get_data() behavior going forward, use numpy.asanyarray(img.dataobj).

* deprecated from version: 3.0
* Raises :class:`~nibabel.deprecator.ExpiredDeprecationError` as of version: 5.0
```

## Solution
replace .get_data()
for nim_4ch.
and nim_2ch.

```
np.asanyarray(nim_2ch.dataobj)
```

## Error

```
saver = tf.compat.v1.train.import_meta_graph('{0}.meta'.format(FLAGS.model_path))

```
replace with
``` 
meta_graph_def = tf.compat.v1.MetaGraphDef()
with open('{0}.meta'.format(FLAGS.model_path), 'rb') as f:
    meta_graph_def.ParseFromString(f.read())

for node in meta_graph_def.graph_def.node:
    if '_output_shapes' in node.attr:
        del node.attr['_output_shapes']

saver = tf.compat.v1.train.import_meta_graph(meta_graph_def)
```


## Error
```
/aortic/eval_aortic_area.py", line 62, in <module>
    image = nim.get_data()
            ^^^^^^^^^^^^^^
```


## Error
replace:
# Read image and label
            image = nib.load(image_name).get_data()
            label = nib.load(label_name).get_data()

            # label is a temporally sparse annotation
            # label_prop has annotation across all time frames
            if label_prop_name:
                label_prop = nib.load(label_prop_name).get_data()
           

with
```
# Read image and label
image = np.asanyarray(nib.load(image_name).dataobj)
label = np.asanyarray(nib.load(label_name).dataobj)

# label is a temporally sparse annotation
# label_prop has annotation across all time frames
if label_prop_name:
    label_prop = np.asanyarray(nib.load(label_prop_name).dataobj)
```