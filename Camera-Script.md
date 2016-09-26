using UnityEngine;
using System.Collections;

public class CameraController : MonoBehaviour
{
	public float cameraSpeed = 4.0f;

	public GameObject cameraRotate;// y
	public float maxRotateLeft = 30.0f;
	public float maxRotateRight = 30.0f;
	public float rotateSpeed = 20.0f;

	public GameObject cameraTilt;// x
	public float minTiltAngle = 20.0f;
	public float maxTiltAngle = 80.0f;
	public float tiltSpeed = 10.0f;

	public GameObject mainCamera;
	public float minDollyDistance = 0.6f;
	public float maxDollyDistance = 1.0f;
	public float dollySpeed = 2000.0f;

	private GameController controllerRef;

	float xPix;
	float yPix;

	Touch touch;

	float touchPosX;
	float touchPosY;
	
	bool isFirstTouch = true;

	Vector3 currentRotateAngle;
	Vector3 targetRotateAngle;

	Vector3 currentTiltAngle;
	Vector3 targetTiltAngle;

	Vector3 currentDollyDistance;
	Vector3 targetDollyDistance;

	float startRotateTouchPosX;
	float rotateAngle;

	float startTiltTouchPosY;
	float tiltAngle;

	float startDollyTouchPosY;
	float dollyDistance;

	void Awake()
	{
		xPix = 1.0f / (1280.0f / Screen.width);
		yPix = 1.0f / (720.0f / Screen.height);

		targetRotateAngle = cameraRotate.transform.localEulerAngles;
		rotateAngle = targetRotateAngle.y;

		targetTiltAngle = cameraTilt.transform.localEulerAngles;
		tiltAngle = targetTiltAngle.x;

		targetDollyDistance = mainCamera.transform.localPosition;
		dollyDistance = targetDollyDistance.y;
	}

	void Start()
	{
		controllerRef = GameObject.FindWithTag ("GameController").GetComponent<GameController>();
	}

	void Update ()
	{
		if (controllerRef.viewLock == false)
		{
			#if UNITY_EDITOR
			{
				touchPosX = (Input.mousePosition.x / xPix);
				touchPosY = (Input.mousePosition.y / yPix);

				TouchPos (touchPosX, touchPosY);
			}
			#endif

			#if !UNITY_EDITOR
			{
				if (Input.touchCount > 0)
				{
					touch = Input.GetTouch(0);
					touchPosX = (touch.position.x / xPix);
					touchPosY = (touch.position.y / yPix);

					TouchPos (touchPosX, touchPosY);
				}
				else isFirstTouch = true;
			}
			#endif

			currentRotateAngle = cameraRotate.transform.localEulerAngles;
			cameraRotate.transform.localEulerAngles = Vector3.Lerp(currentRotateAngle, targetRotateAngle, Time.deltaTime * cameraSpeed);

			currentTiltAngle = cameraTilt.transform.localEulerAngles;
			cameraTilt.transform.localEulerAngles = Vector3.Lerp(currentTiltAngle, targetTiltAngle, Time.deltaTime * cameraSpeed);

			currentDollyDistance = mainCamera.transform.localPosition;
			mainCamera.transform.localPosition = Vector3.Lerp(currentDollyDistance, targetDollyDistance, Time.deltaTime * cameraSpeed);
		}
	}

	void TouchPos (float posX, float posY)
	{
		// camera rotate touch zone (horizontal bottom of screen)
		if (posX > 200 && posX < 1080 && posY > 0 && posY < 150)
		{
			if (isFirstTouch)
			{
				startRotateTouchPosX = posX;
				isFirstTouch = false;
			}
			
			float touchPosXChange = posX - startRotateTouchPosX;
			startRotateTouchPosX = posX;
			
			rotateAngle += (touchPosXChange / rotateSpeed);
			
			if (rotateAngle < (180 - maxRotateLeft)) rotateAngle = (180 - maxRotateLeft);
			if (rotateAngle > (180 + maxRotateRight)) rotateAngle = (180 + maxRotateRight);
			
			targetRotateAngle = new Vector3 (0, rotateAngle, 0);
		}
		
		// camera tilt touch zone (vertical right of screen)
		else if (posX > 1130 && posX < 1280 && posY > 150 && posY < 620)
		{
			if (isFirstTouch)
			{
				startTiltTouchPosY = posY;
				isFirstTouch = false;
			}
			
			float touchPosYChange = posY - startTiltTouchPosY;
			startTiltTouchPosY = posY;
			
			tiltAngle += (touchPosYChange / tiltSpeed);
			
			if (tiltAngle < minTiltAngle) tiltAngle = minTiltAngle;
			if (tiltAngle > maxTiltAngle) tiltAngle = maxTiltAngle;
			
			targetTiltAngle = new Vector3 (tiltAngle, 0, 0);
		}
		
		// camera dolly touch zone (vertical left of screen)
		else if (posX > 0 && posX < 150 && posY > 150 && posY < 620)
		{
			if (isFirstTouch)
			{
				startDollyTouchPosY = posY;
				isFirstTouch = false;
			}
			
			float dollyDistanceYChange = posY - startDollyTouchPosY;
			startDollyTouchPosY = posY;
			
			dollyDistance -= (dollyDistanceYChange / dollySpeed);
			
			if (dollyDistance < minDollyDistance) dollyDistance = minDollyDistance;
			if (dollyDistance > maxDollyDistance) dollyDistance = maxDollyDistance;
			
			targetDollyDistance = new Vector3 (0, dollyDistance, 0);
		}
		
		else isFirstTouch = true;
	}
}
