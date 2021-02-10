```cpp
	void publishRangeVisualization(
		const geometry_msgs::TransformStamped &pose_ref,
		const tf::Vector3 &vector,
		const double &angle,
		std::string ns
	);
```

---

```cpp
void LaserPlaneMerger::publishRangeVisualization(
	const geometry_msgs::TransformStamped &pose_ref,
	const tf::Vector3 &vector,
	const double &angle,
	std::string ns
) {
	if (pub_marker_.getNumSubscribers() == 0) {
		return;
	}

	visualization_msgs::Marker marker;
	marker.pose.position.x = pose_ref.transform.translation.x;
	marker.pose.position.y = pose_ref.transform.translation.y;
	marker.pose.position.z = pose_ref.transform.translation.z;

	tf::Quaternion quat;
	quat.setRPY(0.0, 0.0, angle);

	marker.pose.orientation.x = quat.getX();
	marker.pose.orientation.y = quat.getY();
	marker.pose.orientation.z = quat.getZ();
	marker.pose.orientation.w = quat.getW();

	marker.scale.x = vector.length();
	marker.scale.y = 0.1;
	marker.scale.z = 0.1;

	marker.header.frame_id = global_frame_name_;
	marker.header.stamp = ros::Time::now();

	marker.ns = ns;
	marker.action = visualization_msgs::Marker::ADD;
	marker.type = visualization_msgs::Marker::ARROW;
	marker.id = 3;

	marker.color.a = 1.0f;
	marker.color.r = 1.0f;
	marker.color.g = 1.0f;
	marker.color.b = 0.0f;

	pub_marker_.publish(marker);
}
```

---

```cpp
	if (++counter <= 1/*500 && (counter % 50 == 0)*/) {
		printf("PUBLISH! %d\r\n", counter);
		publishRangeVisualization(pose_ref, v, angle_ref, std::to_string(counter));
	}
	if (counter == 2/*500 && (counter % 50 == 0)*/) {
		publishRangeVisualization(pose_ref, v, angle, std::to_string(counter));
	}
	if (counter == 3/*500 && (counter % 50 == 0)*/) {
		publishRangeVisualization(pose_ref, v, angle_relative, std::to_string(counter));
	}
```

---

```cpp
	/*
	// ranges are filled from "right" to "left" but all calculations were performed in the opposite manner
	for (auto it = pos_obs_global_final.rbegin(); it != pos_obs_global_final.rend(); it++) {
		scan_merged.ranges.push_back((*it)->distance);
	}
	*/
```