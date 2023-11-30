The purpose of this page is to provide responses to questions that we are frequently asked. Information on issues related to scene trouble shooting may also be found in this documentation page: [[Scene Troubleshooting|Scene-Troubleshooting]].

- [Where can I buy the FLIP Fluids addon?](Frequently-Asked-Questions#where-can-i-buy-the-flip-fluids-addon)
- [How do I download the FLIP Fluids addon?](Frequently-Asked-Questions#how-do-i-download-the-flip-fluids-addon-product-files)
- [Are future version updates free?](Frequently-Asked-Questions#are-future-version-updates-free)
- [Can the FLIP Fluids addon be installed on multiple systems?](Frequently-Asked-Questions#can-the-flip-fluids-addon-be-installed-on-multiple-systems)
- [How do I update the FLIP Fluids addon to a new version?](Frequently-Asked-Questions#how-do-i-update-the-flip-fluids-addon-to-a-new-version)
- [Can I use the addon for commercial purposes?](Frequently-Asked-Questions#can-i-use-the-addon-for-commercial-purposes)
- [How is the FLIP Fluids addon licensed?](Frequently-Asked-Questions#how-is-the-flip-fluids-addon-licensed)
- [What is the difference between Blender's Mantaflow fluid simulator and the FLIP Fluids addon?](Frequently-Asked-Questions#what-is-the-difference-between-blenders-mantaflow-fluid-simulator-and-the-flip-fluids-addon)
- [Why are some features hidden behind the Developer Tools option?](Frequently-Asked-Questions#why-are-some-features-hidden-behind-the-developer-tools-option)
- [What are the limitations of the FLIP Fluids addon?](Frequently-Asked-Questions#what-are-the-limitations-of-the-flip-fluids-addon)
- [Can FLIP Fluids addon simulations be exported to Unreal Engine?](Frequently-Asked-Questions#can-flip-fluids-addon-simulations-be-exported-to-unreal-engine)
- [Can the fluid simulation push around rigid body objects?](Frequently-Asked-Questions#can-the-flip-fluids-simulator-push-around-rigid-body-objects)
- [Can the FLIP Fluids simulator be used to produce scientific/engineering simulations?](Frequently-Asked-Questions#can-the-flip-fluids-simulator-be-used-to-produce-scientificengineering-simulations)
- [Does the FLIP Fluids simulator support Blender forces and force fields?](Frequently-Asked-Questions#does-the-flip-fluids-simulator-support-blender-forces-and-force-fields)
- [Does the FLIP Fluids simulator support mixing multiple fluids and materials?](Frequently-Asked-Questions#does-the-flip-fluids-simulator-support-mixing-multiple-fluids-and-materials)
- [Can the FLIP Fluids addon be used for ship wake simulations?](Frequently-Asked-Questions#can-the-flip-fluids-addon-be-used-for-ship-wake-simulations)
- [My CPU is running under 100% usage while simulating. Is this normal?](Frequently-Asked-Questions#my-cpu-is-running-under-100-usage-while-simulating-is-this-normal)
- [Is the FLIP Fluids simulator GPU accelerated?](Frequently-Asked-Questions#is-the-flip-fluids-simulator-gpu-accelerated)

***

### Where can I buy the FLIP Fluids addon?

See the [Official Marketplaces of the FLIP Fluids Addon](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Official-Marketplaces-of-the-FLIP-Fluids-Addon) page for where the FLIP Fluids addon is available for sale.

***

### How do I download the FLIP Fluids addon product files?

See the [Official Marketplaces FAQ](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Official-Marketplaces-of-the-FLIP-Fluids-Addon#how-do-i-download-the-flip-fluids-addon-product-files) for how to download the FLIP Fluids addon product files.

***

### Are future version updates free?

Yes! All future version updates for the product are provided at no extra cost.

***

### Can the FLIP Fluids addon be installed on multiple systems?

Yes! There is no restrictions for how many systems the product can be installed on.

***

### How do I update the FLIP Fluids addon to a new version?

Before updating to a new version, you must first uninstall the previous version. In short, the safest way to update to a new version is to:
1. Restart Blender
2. Uninstall previous version
3. Restart Blender
4. Install new version
5. Restart Blender

- For detailed instructions on how to install or uninstall the addon, see: [[Addon Installation and Uninstallation|Addon-Installation-and-Uninstallation]].
- For how to download new versions of the FLIP Fluids addon, see the [Official Marketplaces FAQ: How do I download the FLIP Fluids addon product files?](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Official-Marketplaces-of-the-FLIP-Fluids-Addon#how-do-i-download-the-flip-fluids-addon-product-files)

***

### Can I use the addon for commercial purposes?

Yes! Everything that you create with the addon is completely owned by you. There are no restrictions for what you can and cannot do with the content that you create.

***

### How is the FLIP Fluids addon licensed?

The FLIP Fluids addon and content uses multiple licenses: **GPL**, **MIT**, and **Standard Royalty Free**. In general:

- The Blender addon code is licensed under the **GPL**.
- The fluid engine is licensed under the **MIT license**.
- Some addon and product content will be using a **Standard Royalty Free** license. This license may cover content such as media (images/textures/videos), Blend files, materials, presets.
Source code files will state their license at the top of the file. Assets will include a license file and information in their containing directory.

***

### What is the difference between Blender's Mantaflow fluid simulator and the FLIP Fluids addon?

The FLIP Fluids addon and Mantaflow are both FLIP-based simulators. Mantaflow is the new fluid simulation system that was introduced into Blender 2.82. 'FLIP' is the name of a simulation technique that is popular for simulating fluids and is also found in many other professional liquid simulation tools.

Although Mantaflow and the FLIP Fluids addon both use the FLIP simulation technique, they are very different in what features are available, how features were implemented, and how the projects are developed. Mantaflow is a simulation tool for creating both liquid and gaseous/smoke simulation effects. Our FLIP Fluids project focuses strictly on liquid fluid simulation and we put a large development effort into reliability, stability, learning resources, and workflow features to help you create beautiful liquid simulation effects as quickly and as painlessly as possible.

#### Is the FLIP Fluids addon still relevant now that Mantaflow has been integrated into Blender?

The short answer is Yes! At the time of this writing, it has now been one year since Mantaflow has been added as the default fluid simulation system in Blender 2.82 (February 2020). Since then, our FLIP Fluids addon has continued to be a popular alternative to the Mantaflow simulator and has only grown in popularity.

Over the past year since it's official release, Blender Mantaflow has come a long way in improvements, adding bug fixes and impressive new features. Our FLIP Fluids addon has also continued to improve and stay as a competitive alternative - and thanks to the amazing support from the Blender Community and funding via sales, we're still able to keep up development on a daily basis.

Many of the aspects described in the topic below are still relevant reasons why our FLIP Fluids addon remains one of the [Blender Market's best selling products](https://blendermarket.com/products?sort_sales=desc) and a popular choice as a liquid simulation tool for Blender.

_**Update:** The most recent weekly report from the Mantaflow maintainer was posted in September 2021 ([view report here](https://wiki.blender.org/wiki/User:Sebbas/Reports/2021#September_06_-_10)). According to a Blender developer, the Mantaflow fluid simulator currently has no active developer and current bugs will be marked as Known Issues ([developer comment here](https://projects.blender.org/blender/blender/issues/77170#issuecomment-322975) | [known issues here](https://projects.blender.org/blender/blender/issues?&q=Mantaflow))._

#### What are the benefits to your FLIP Fluids addon, compared to Blender's new built in Mantaflow solver?

Paraphrased from this [Twitter thread](https://twitter.com/MasonBlender/status/1228761234855485440) (February 15, 2020).

> Most commonly mentioned by our users is that we are further developed for stability and usability compared to Mantaflow. It's been over 2 years since we began the FLIP Fluids beta. I think a large contributor to our success was that we released a very polished product that was stable and just seemed to 'work'.
>
> Since release, funding through market sales has allowed us continue development full time for the last 20 months. It's these thousands of hours of continued development that has furthered the usability, optimization, stability, and expanded features.
>
> Usability: A large focus of our development is in usability and workflow features. Providing tools to help artists create simulation effects quickly and painlessly. Recently we have re-designed our product page to better highlight our usability features: https://blendermarket.com/products/flipfluids
>
> Stability: Our fluid engine rarely ever crashes during simulation. Our beta testers really stressed our engine, putting it into situations we had never expected. Stability has been mentioned frequently as something that helps our users to run complex and long running simulations.
>
> Customer Support: Another large focus for us is providing responsive support Monday - Friday. We have maintained a 5 star rating on the Blender Market and many reviews mention our helpful support. Communication with our users is very important for us to help improve our addon.
>
> Documentation: Upon release, our documentation was a bit sparse. Over time, through support and feedback, we were able to better understand our users' needs. Adding and improving on many topics, filling out our settings/UI docs with helpful notes and tips on common issues.
>
> FLIP Fluids and Mantaflow are both simulation tools that use the FLIP sim method. There will be strengths/weaknesses for both software solutions. Mantaflow is a huge improvement for Blender's fluidsim tools and is attracting many new users to Blender for simulation effects.
>
> Mantaflow has only recently been officially released in Blender. There is room for improvement in usability and stability at the moment, but it's great to know that the Blender Foundation is funding further development of the integration to improve and expand on the simulator.

#### What are the differences in how the FLIP Fluids addon and Mantaflow projects are developed?

Mantaflow is funded and developed by the Blender Foundation. The FLIP Fluids addon is developed by a small team independent of Blender and funded by sales though [official marketplaces](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Official-Marketplaces-of-the-FLIP-Fluids-Addon) where the FLIP Fluids addon is sold. Thanks to the generous amount of support from the Blender community, we have been able to continue development and improve our product on a full-time basis since the initial release in May 2018!

For more information on how the FLIP Fluids addon is developed, [see this comment](https://devtalk.blender.org/t/flip-fluids-as-the-next-official-fx-solver-in-blender-2-82/9984/2).

***

### Why are some features hidden behind the Developer Tools option?

Current bugs in Blender or stability issues in Blender can affect some features of the FLIP Fluids addon. Since these features are affected by an issue that is outside of our control, these features will be hidden by default. Enable the developer tools option in the FLIP Fluids preferences menu to unhide these features. The preferences menu can be opened with _**Help > FLIP Fluids > FLIP Fluids Preferences**_.

For the current issues, affected features, and workarounds, see the [[Preferences > Developer Tools|Preferences-Menu-Settings#developer-tools]] documentation.

***

### What are the limitations of the FLIP Fluids addon?

Is the **FLIP Fluids addon** right for your project? The FLIP Fluids addon is a liquid simulation tool based on the popular FLIP simulation method which is short for **FL**uid **I**mplicit **P**article. You should always choose the right tool for the job, and like a hammer, this addon might not always be the right tool to use. 

There may be limitations in the FLIP Fluids development project, limitations in the FLIP simulation method, or limitations of Blender that may affect success in creating your desired fluid effect. See this documentation topic that details common limitations of the FLIP Fluids addon and Blender: [Limitations of the FLIP Fluids addon](Limitations-of-the-FLIP-Fluids-addon).

***

### Can FLIP Fluids addon simulations be exported to Unreal Engine?

Export of a FLIP Fluids addon simulation to Unreal Engine is only partially supported. Simulations can be exported to the Alembic (.abc) format, but only the fluid surface can be imported into Unreal Engine. Whitewater (foam/bubble/spray) and fluid particles cannot be imported into Unreal Engine due to the limitation that the Alembic mesh must contain polygon geometry. The whitewater and fluid particles contain only vertex geometry and do not contain polygons.

> From: [Unreal Engine 5.0 Documentation > Alembic File Importer > Importing Alembic Files](https://docs.unrealengine.com/5.0/en-US/alembic-file-importer-in-unreal-engine/)  
> _**Warning:** Currently, Unreal Engine only supports meshes containing three and four-sided polygons. Your Alembic data will fail to load if your geometry contains any polygons with greater than four sides, or if your geometry is made from NURBS or SubDiv surfaces._

Related Topic: [[Alembic Export Support > Alembic export for use in other software|Alembic-Export-Support#alembic-export-for-use-in-other-software]]

***

### Can the FLIP Fluids simulator push around rigid body objects?

See [[Limitations of the FLIP Fluids addon: Fluid and Rigid Body Interaction|Limitations-of-the-FLIP-Fluids-addon#fluid-and-rigid-body-interaction]]

***

### Can the FLIP Fluids simulator be used to produce scientific/engineering simulations?

See [[Limitations of the FLIP Fluids addon: Usage in Scientific or Engineering simulations|Limitations-of-the-FLIP-Fluids-addon#usage-in-scientific-or-engineering-simulations]]

***

### Does the FLIP Fluids simulator support Blender forces and force fields?

Force fields are supported using our own custom force field physics system. However, there are some limitations to be aware about: [[Limitations of the FLIP Fluids addon: Force Field Support|Limitations-of-the-FLIP-Fluids-addon#force-field-support]]

***

### Does the FLIP Fluids simulator support mixing multiple fluids and materials?

See [[Limitations of the FLIP Fluids addon: Multiple Fluid Interaction and Mixing Fluid Materials|Limitations-of-the-FLIP-Fluids-addon#multiple-fluid-interaction-and-mixing-fluid-materials]]

***

### Can the FLIP Fluids addon be used for ship wake simulations?

See [[Tips for Creating Ship Simulations|Tips-for-Creating-Ship-Simulations]]

***

### My CPU is running under 100% usage while simulating. Is this normal?

Yes, this is normal. See: [[Performance Notes and Tips > Performance FAQ|Performance-Notes-and-Tips#my-cpu-is-running-under-100-usage-while-simulating-is-this-normal]] for more information.

***

### Is the FLIP Fluids simulator GPU accelerated?

The FLIP Fluids simulator is not GPU accelerated. See: [[Performance Notes and Tips > Performance FAQ|Performance-Notes-and-Tips#is-the-flip-fluids-simulator-gpu-accelerated]] for more information.